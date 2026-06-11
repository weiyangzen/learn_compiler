# Research: sources/llvm-project/clang/test/CodeGenCXX/static-data-member.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-data-member.cpp`
Broad coverage for static data member emission: plain `static const`, template statics with internal linkage, guarded template statics, constant folding through member lookup, and static members in unions. The ELF vs Mach-O split is important because COMDAT handling differs, and several checks verify whether guards are present or absent in the right cases. High-risk areas are duplicate initialization, wrong linkage/visibility, and misclassifying constant-initialized members as needing runtime stores.
