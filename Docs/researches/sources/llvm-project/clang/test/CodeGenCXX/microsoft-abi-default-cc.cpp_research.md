# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-default-cc.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-default-cc.cpp`
Ensures explicit/default calling convention spelling is treated equivalently for free functions and methods, across non-MS (`cdecl`-style) and Windows MS ABI (`thiscall`/`cdecl`) targets. The file checks both declarations and out-of-line definitions, plus a template declaration in `PR31656`; risk is duplicate declaration mismatch or wrong default CC assignment during mangling/codegen.
