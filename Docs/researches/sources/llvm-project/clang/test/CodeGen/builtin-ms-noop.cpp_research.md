# Research: sources/llvm-project/clang/test/CodeGen/builtin-ms-noop.cpp

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-ms-noop.cpp`
MS extensions regression for `__noop` on `x86_64-unknown-unknown` with `-fms-extensions`. It checks that `__noop` evaluates to zero-like expressions without constructing temporaries or running `A::~A`, so the integration role is “parse and erase” rather than runtime codegen; risk is accidental side-effect emission during semantic lowering.
