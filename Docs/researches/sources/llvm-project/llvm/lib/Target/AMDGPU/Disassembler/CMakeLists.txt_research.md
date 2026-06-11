# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/CMakeLists.txt

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/CMakeLists.txt`
- Purpose: Builds the `LLVMAMDGPUDisassembler` component library from `AMDGPUDisassembler.cpp`.
- Important configuration:
  - Adds both current binary/source parent directories to include paths, which is typical for generated table includes and sibling target headers.
  - Links against `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `CodeGenTypes`, `MC`, `MCDisassembler`, and `Support`.
  - Registers the library as part of the `AMDGPU` LLVM component.
- Integration role:
  - This is the build glue that makes the disassembler available to LLVM’s MC/disassembly pipeline and ensures generated tables and target metadata libraries are linked.
- Risk/study note:
  - If new decode helpers start depending on additional target-side utilities, this file is where missing link-component errors surface first.
