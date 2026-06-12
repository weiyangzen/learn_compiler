# Research: sources/llvm-project/bolt/test/runtime/X86/lp-fragment-start.s

## Purpose
This X86-64 assembly regression test verifies that landing pads at split-function fragment entries are preserved during unwinding. It constructs a C++ exception case where profile-driven splitting places a landing pad at the start of a cold fragment.

## Important APIs/data structures
The file defines `main` in assembly with CFI, LSDA, `.gcc_except_table`, C++ runtime calls, and labels such as `.Ltmp5` for the landing pad. Embedded `FDATA` directs BOLT split placement.

## Control flow
`main` allocates and throws a `std::runtime_error`, with exception table entries routing different call ranges to `.Ltmp2` or `.Ltmp5`. The catch path prints `failed successfully`; nonmatching exceptions resume unwinding.

## Dependencies
The test uses `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang++`, C++ exception runtime symbols, `llvm-bolt`, and `FileCheck`.

## Integration points
It specifically exercises BOLT `--split-functions`, `--split-eh`, `--split-all-cold`, and split-point reporting for `main`.

## Risks
Landing pad omission at fragment boundaries would make unwinding jump to invalid or missing EH code. The hand-written LSDA must stay synchronized with labels and split profile annotations.

## Test/build signals
`FileCheck` expects BOLT to print a hot-cold split point immediately before `.LLP1`, and the bolted binary must print `failed successfully`.
