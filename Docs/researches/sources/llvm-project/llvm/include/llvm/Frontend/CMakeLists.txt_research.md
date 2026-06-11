# Research: sources/llvm-project/llvm/include/llvm/Frontend/CMakeLists.txt

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/CMakeLists.txt`
- Purpose: top-level build configuration for LLVM frontend include-side generation.
- Content: only adds `OpenACC` and `OpenMP` subdirectories.
- Integration role: this file is the entry point that enables directive-related TableGen outputs under `llvm/Frontend`.
- Study note: there is no generic frontend target here; generated artifacts are delegated to subdirectory `CMakeLists.txt` files.
