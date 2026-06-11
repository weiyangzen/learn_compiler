# Research: sources/llvm-project/llvm/lib/MCA/CMakeLists.txt

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MCA/CMakeLists.txt`
Builds the `LLVMMCA` component library. It enumerates all source files that form the MCA pipeline simulator, exposes headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/MCA`, and links only against `MC` and `Support`.

Integration role is build-graph definition: it establishes MCA as a standalone LLVM component layered on top of MC. Study note: there are no conditional sources or per-target options visible here, so feature variation likely happens in code, not CMake.
