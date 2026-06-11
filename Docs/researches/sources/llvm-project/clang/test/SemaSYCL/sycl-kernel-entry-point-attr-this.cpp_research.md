# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-this.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-this.cpp`
This file validates the rule that `this` cannot appear in potentially evaluated expressions inside a SYCL kernel entry-point body, while still allowing unevaluated or otherwise safe uses. Important cases are `S1`-`S9` for valid patterns (`sizeof(this)`, `decltype(this)`, `noexcept`, `typeid` in non-evaluated contexts, `requires` expressions) and `B1`-`B9` for invalid direct or implicit uses, including C++23 explicit object parameters. It depends on `-verify`, multiple language modes, and template instantiation timing; integration-wise it exercises body checking after attribute application, with known gaps around uninstantiated definitions explicitly documented.
