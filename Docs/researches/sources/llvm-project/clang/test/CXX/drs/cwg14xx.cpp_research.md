# Research: sources/llvm-project/clang/test/CXX/drs/cwg14xx.cpp

Source group: `group-005093-e257626da25f`
Grouped report: `Docs/researches/groups/group-005093-e257626da25f_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg14xx.cpp`
Purpose: `-verify` regression coverage for CWG 1413-1496 plus dual execution under the normal and `-fexperimental-new-constant-interpreter` evaluators. Important symbols include the dependent-expression tests in `cwg1413`, `nullptr`-to-`bool` cases in `cwg1423`, module-independent template deduction tests in `cwg1432`, constexpr/union/defaulted-constructor stress in `cwg1460`, aggregate/list-init behavior in `cwg1467`, linkage and friend lookup in `cwg1477`, and partial-specialization ordering in `cwg1495`. Dependencies are minimal libc++-style `std::initializer_list` scaffolding and Clang builtins like `__is_trivial`; the file integrates as a cross-check that both constant evaluators emit the same semantics and diagnostics. Risks/study notes: several sections explicitly reference open or superseded DRs, and `cwg1460` is especially dense with constant-evaluation edge cases that are easy to regress when touching union initialization or constexpr constructor rules.
