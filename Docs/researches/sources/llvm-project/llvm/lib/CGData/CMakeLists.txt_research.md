# Research: sources/llvm-project/llvm/lib/CGData/CMakeLists.txt

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/CMakeLists.txt`
Build file for the `LLVMCGData` component library, collecting the codegen-data reader/writer/record/tree/map sources, exporting headers from `llvm/CGData`, depending on generated intrinsics, and linking against `BitReader`, `BitWriter`, `Core`, `Support`, and `Object`. Integration role is purely component assembly inside LLVM’s build graph; study this first to see the subsystem boundary and required LLVM libraries.
