# Research: sources/llvm-project/clang/examples/LLVMPrintFunctionNames/CMakeLists.txt

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/examples/LLVMPrintFunctionNames/CMakeLists.txt`
Builds the LLVM-level print plugin module and sets `LLVM_EXPORTED_SYMBOL_FILE` so only intended entry points are exported; Windows/Cygwin again gets explicit component links. Integration role is example packaging for codegen-pass-based plugins. The export file matters for plugin binary hygiene.
