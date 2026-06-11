# Research: sources/llvm-project/clang/include/clang/Driver/Types.def

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/Types.def`
- Purpose: declarative table of driver input/output types, their preprocessed counterparts, temp suffixes, and legal compilation phases.
- Important symbols/config: each `TYPE(NAME, ID, PP_TYPE, TEMP_SUFFIX, ...)` entry defines one `types::ID`; covers C/C++/ObjC/OpenCL/CUDA/HIP/HLSL, headers/modules, assembler, Fortran, LLVM IR/LTO, PCH/PCM, dependency files, fatbins, DX containers, etc.
- Dependencies/integration: included by `Types.h` and any code generating type metadata; phase sequences directly drive driver action construction.
- Risks: table order and duplicate user-facing names with different IDs are intentional; changing phase lists or suffixes affects driver behavior globally.
- Study notes: this file is the single source of truth for type-to-phase mapping.
