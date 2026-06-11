# Research: sources/llvm-project/clang/test/DebugInfo/CXX/aix-static-init.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/aix-static-init.cpp`
Purpose: checks AIX/XCOFF debug info for compiler-generated global ctor/dtor/finalizer helpers. Key symbols are `__cxx_global_var_init`, `__dtor_v`, `__finalize_v`, `_GLOBAL__sub_I__`, `_GLOBAL__D_a`, plus zero-line vs source-line `DILocation` distinctions. Integration is ABI-specific global init lowering with artificial subprogram metadata.
