# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_riscv64.h

## Purpose
This header declares the RISC-V 64-bit Linux native register context. It defines the minimal architecture-specific contract for GPR and optional FPR support.

## Important APIs/data structures
`NativeRegisterContextLinux_riscv64` derives from `NativeRegisterContextLinux`. Public overrides provide register metadata access, individual/all-register access, invalidation, expedited registers, and dynamic register offsets. Private members are validity flags and `RegisterInfoPOSIX_riscv64::GPR`/`FPR` buffers.

## Control flow
The declared helpers classify GPR/FPR registers, compute FP offsets, and calculate the current register-context size based on feature availability. GPR and FPR reads/writes are exposed as protected overrides for the generic Linux register-context base.

## Dependencies
It depends on `NativeRegisterContextLinux`, `RegisterInfoPOSIX_riscv64`, and `<asm/ptrace.h>`. The declaration is gated to `__riscv` with `__riscv_xlen == 64`.

## Integration points
The `.cpp` factory instantiates this class for RISC-V targets. The base class supplies ptrace regset operations and `NativeThreadLinux` exposes the instance to LLDB's native thread protocol.

## Risks
The header advertises dynamic offsets even though the implementation is simpler than arm64; consumers must still ask register metadata rather than assuming fixed global offsets. Any future vector-extension support would require new buffers, feature probes, and all-register serialization changes.

## Test/build signals
RISC-V Linux builds validate the declaration and kernel header availability. Runtime tests should focus on FP feature masking and correct buffer-size behavior for all-register APIs.
