# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/LinuxPTraceDefines_arm64sve.h

## Purpose
`LinuxPTraceDefines_arm64sve.h` defines LLDB-local constants and layout helpers for Linux AArch64 SVE and ZA ptrace/signal contexts.

## Important APIs/data structures
The file defines vector-length constants (`vq_bytes`, `vq_min`, `vq_max`, `vl_min`, `vl_max`), register counts, validation/conversion helpers, signal-frame offset helpers, `user_sve_header`, `user_za_header`, ptrace flags, and ptrace payload offset/size functions.

## Control flow
All behavior is inline arithmetic. Functions convert between vector length and quadword count, compute aligned offsets, and choose FPSIMD versus SVE ptrace size based on `flags & ptrace_regs_mask`.

## Dependencies
It depends on `<cstdint>` and lives under `lldb_private::sve`.

## Integration points
Native Linux AArch64 register-context code uses these layout formulas when reading or writing variable-length SVE state via ptrace and when decoding signal frames.

## Risks
This file mirrors Linux kernel ABI layout. Any mismatch in alignment, size, or flag semantics can corrupt register reads or writes for SVE/ZA state.

## Test/build signals
AArch64 SVE register tests should cover minimum and large vector lengths, FPSIMD fallback, SVE payload offsets, and size calculations.
