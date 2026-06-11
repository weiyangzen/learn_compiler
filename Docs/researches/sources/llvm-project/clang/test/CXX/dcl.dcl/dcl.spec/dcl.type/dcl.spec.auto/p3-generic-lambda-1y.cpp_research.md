# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3-generic-lambda-1y.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3-generic-lambda-1y.cpp`
Purpose: early generic-lambda test bed for `auto` parameters, packs, member pointers, generic function pointers, and invalid `decltype(auto)` parameters. Symbols/config: many lambdas `GL1..GL4`, local `l1..l4`, struct `A`, and intentionally bad forms like `auto (*)(auto)` or `char auto::*`. Integration/risk/study: parser + deduction coverage for generic lambda parameters, with some historically rough diagnostics.
