# Research: sources/llvm-project/clang/lib/AST/CMakeLists.txt

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/CMakeLists.txt`
Build configuration shows the bytecode interpreter is compiled into `clangAST`, not a separate library. It also generates `Opcodes.inc` from `ByteCode/Opcodes.td` via `clang_tablegen`, making opcode schema generation part of normal AST builds.

Important configuration points are `LLVM_LINK_COMPONENTS`, the `Opcodes` TableGen target, the long `add_clang_library(clangAST ...)` source list including all visible ByteCode files, and `DEPENDS Opcodes`. Integration role: this confirms the interpreter is tightly coupled to AST internals and its generated opcode headers are build-critical.

Risk/study note: build breakage or ABI drift can come from either source edits or opcode schema changes. The FIXME at top explicitly says interpreter entry points should eventually move out of `clangAST`, so current layering is known to be imperfect.
