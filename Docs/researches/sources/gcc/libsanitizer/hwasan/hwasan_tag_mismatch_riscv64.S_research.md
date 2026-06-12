# Research: sources/gcc/libsanitizer/hwasan/hwasan_tag_mismatch_riscv64.S

## Purpose
Provides the RISCV64 runtime entry used after compiler-generated HWASan access checks detect a tag mismatch. Its job is to complete register capture and transfer control to the C++ mismatch reporter.

## Important APIs/data structures
Exports `__hwasan_tag_mismatch_v2`. The central data structure is again an implicit shared stack frame laid out by the compiler-emitted `__hwasan_check_*` code and extended here by saving the remaining integer registers into fixed offsets. The saved stack pointer address is later interpreted by `ReportRegisters`.

## Control flow
The routine sets unwind CFA state relative to the caller of `__hwasan_check_*`, then saves `x31` down through `x2` into the reserved stack slots, skipping registers already saved by the check thunk. It copies `sp` into `x12` and calls `__hwasan_tag_mismatch4`, which moves into the C++ reporting path. There is no short-granule retry path here; RISCV64 uses the newer `_v2` contract only.

## Dependencies
Built only for `__riscv` with 64-bit XLEN. It depends on the backend's emitted frame shape, sanitizer assembly helpers, and the external C++ symbol `__hwasan_tag_mismatch4`.

## Integration points
Ties together RISCV backend instrumentation and `hwasan_report.cpp`. The comment block gives the exact slot map that `ReportRegisters` assumes when printing the failure context. This file is also part of the runtime/compiled-binary ABI: instrumented code must target a runtime that exports this symbol.

## Risks
Any drift between backend-generated save slots and the hard-coded offsets here breaks unwinding and register reporting. Because only `_v2` exists, runtime compatibility is stricter than in the AArch64 file. The code also assumes that the frame pointer is already valid when it sets CFA state.

## Test/build signals
Architecture guards and the explicit fixed offsets are the main signals. Successful build requires `__hwasan_tag_mismatch4` and matching backend instrumentation support. There are no in-file assertions or tests; verification is indirect through correct HWASan reports on RISCV64.
