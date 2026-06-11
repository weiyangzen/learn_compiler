# Research: sources/llvm-project/clang/test/ASTSYCL/ast-print-sycl-kernel-call.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTSYCL/ast-print-sycl-kernel-call.cpp`
AST-print regression ensuring the synthetic SYCL machinery is not printed as implementation noise. The printed source should show a normal template member with `kernel();` and a concrete specialization call site; this guards pretty-printer behavior for attributed SYCL entry points.
