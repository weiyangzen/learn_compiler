# Research: sources/llvm-project/clang/test/AST/ByteCode/int-as-ptr-arith.c

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/int-as-ptr-arith.c`
IR-generation test, not a diagnostic test: it checks that integer arithmetic performed on pointer-to-integer casts lowers to `getelementptr` plus `ptrtoint` consistently for C and C++ frontends, both interpreters, and x86_64 vs AVR. Important globals are `ptrasintadd1..6`; integration role is ABI/codegen correctness for constant folding of pointer-as-integer arithmetic, with target-dependent expected text (`65535` vs `-1`).
