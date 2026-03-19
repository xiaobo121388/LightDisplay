# Project Guidelines

## Project Type
This workspace is a Minecraft Bedrock or NetEase MC Studio resource pack focused on custom materials and shaders. It is not a conventional C++ application even though it lives under a Cpp workspace folder.

## Key Entry Files
- Start from manifest.json to confirm the resource-pack type and compatibility constraints. The pack targets an old engine baseline with min_engine_version 1.13.0.
- Treat materials/common.json, materials/fancy.json, materials/sad.json, and materials/gameface.json as material entry lists. They decide which .material files are loaded and may inject extra defines such as FANCY.
- studio.json and work.mcscfg are MC Studio workspace metadata. They are useful for editor context, not for runtime behavior.

## Rendering Structure
- The real rendering bindings live in .material files under materials/.
- .material files bind logical shader names such as shaders/renderchunk.vertex, shaders/renderchunk.geometry, and shaders/renderchunk.fragment.
- Shader implementations are usually in shaders/hlsl/ and occasionally shaders/glsl/. Do not assume both backends exist for every logical shader.
- Some logical shader references in .material files are not present in this workspace because they come from engine or editor built-in resources. Missing local files are not automatically an error.

## Conventions
- Before editing a shader, identify the .material file that references it. For terrain work, inspect materials/terrain.material first. For entities, inspect materials/entity.material. For sky rendering, inspect materials/sky.material.
- When changing visual variants, check whether the active entry json adds defines. Example: materials/fancy.json adds FANCY to several materials, so shader changes may need to respect that define path.
- Preserve the existing material schema in each file. Some files use a top-level materials object, while others use material names directly as top-level keys.
- Keep logical shader names and file families aligned. If a material points to renderchunk, related overrides usually live in the renderchunk shader files.
- Treat biomes_client.json as part of the visual pipeline for fog and water color issues. Not every visual problem should be solved in shaders.

## Build And Test
- There is no normal build, unit test, or lint workflow in this workspace.
- Do not invent compile or test commands.
- Validation is manual: reload the resource pack in MC Studio or the target client, then verify the affected rendering path in game.

## Editing Guidance
- Keep changes minimal and localized because material names, shader names, defines, and vertex field layouts are tightly coupled.
- Avoid assuming modern Bedrock shader syntax or newer engine features unless the existing files already use them.
- When adding a new shader path or variant, update the relevant .material binding and any material list json that should load it.