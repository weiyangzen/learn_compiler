# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_riscv64.cpp

## Purpose
This file implements LLDB's native Linux register context for 64-bit RISC-V. It supports general-purpose registers and conditionally exposes floating-point registers when the kernel regset probe succeeds.

## Important APIs/data structures
Main APIs include the architecture factory, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `InvalidateAllRegisters`, and register-set metadata queries. Important data structures are `RegisterInfoPOSIX_riscv64::GPR`, `RegisterInfoPOSIX_riscv64::FPR`, validity flags, and the `RegisterInfoPOSIX_riscv64` feature mask.

## Control flow
Creation probes `NT_FPREGSET` using `PTRACE_GETREGSET`; if it succeeds, the floating-point register-set mask is enabled. Register reads special-case `x0` as immutable zero, then read GPR or FPR buffers lazily and copy out bytes. Writes ignore writes to `x0`, otherwise update the relevant cached buffer and flush it. All-register save/restore sizes are computed dynamically from whether FP is present.

## Dependencies
The file depends on `NativeProcessLinux`, `Procfs`, `RegisterInfoPOSIX_riscv64`, `HostInfo`, `DataBufferHeap`, `RegisterValue`, Linux `ptrace`, `elf.h`, and `sys/uio.h`.

## Integration points
The factory path connects this class to `NativeThreadLinux`. Register metadata and FP feature exposure come from `RegisterInfoPOSIX_riscv64`, while Linux regset transport is inherited from `NativeRegisterContextLinux`.

## Risks
The FP register set is feature-probed once at context creation, so unusual runtime kernel behavior could hide or expose FP inconsistently. Offset calculations assume the POSIX register info lays out FPR data immediately after GPR data. Writes to `x0` intentionally do nothing, which must remain visible to tests as architectural behavior rather than a failure.

## Test/build signals
Build coverage requires a 64-bit RISC-V Linux configuration. Runtime tests should include GPR read/write, `x0` immutability, FP-present and FP-absent targets, and all-register save/restore buffer-size validation.
