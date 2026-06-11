# Research: sources/llvm-project/clang/test/CodeGenCXX/static-member-variable-explicit-specialization.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-member-variable-explicit-specialization.cpp`
Extensive coverage of static member variable explicit specializations, ordered vs unordered dynamic initialization, ELF/Mach-O differences in `llvm.global_ctors`, `llvm.used`, and a `selectany` mode. The visible template families are `A`, `S`, variable templates `x`, namespaces `ns`, and recursive `Fib`/`Fib2`. This is a strong integration file for dynamic-init grouping and linker-retention semantics; the failure modes are duplicate init stubs, missing ordered init in `_GLOBAL__sub_I`, or wrong linkage on specialized variables.
