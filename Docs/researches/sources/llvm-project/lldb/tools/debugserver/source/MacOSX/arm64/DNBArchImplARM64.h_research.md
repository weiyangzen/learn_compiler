# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/arm64/DNBArchImplARM64.h

## Purpose
`DNBArchImplARM64.h` declares the ARM64 implementation of debugserver's architecture protocol, including register access, stepping, breakpoint/watchpoint management, SVE/SME support, and register-state caching.

## Important APIs and Data Structures
`DNBArchMachARM64` derives from `DNBArchProtocol`. Key public APIs include `Initialize`, `Create`, `GetRegisterSetInfo`, `GetRegisterValue`, `SetRegisterValue`, register-context get/set, save/restore, `GetPC`, `SetPC`, `GetSP`, lifecycle hooks, hardware breakpoint/watchpoint operations, `AlignRequestedWatchpoint`, and CPU feature probes for SME/SME2. Register sets are enumerated as GPR, VFP, EXC, SVE, SME, and DBG. `Context` groups architectural state, while `State` adds debug state and per-register-set read/write errors.

## Control Flow
The header establishes the contract used by `MachThread`: register operations flow through cached `State`, while thread lifecycle hooks update stepping and watchpoint state. Hardware watchpoints may be aligned into one or two `WatchpointSpec` records before being installed as BAS or MASK watchpoints. Save/restore uses a map from generated save IDs to `Context` snapshots.

## Dependencies
Compilation is gated to ARM targets and `ARM_THREAD_STATE64_COUNT`. The header includes `<mach/thread_status.h>`, `<map>`, `<vector>`, the local SME fallback when needed, and `DNBArch.h`. It forward-declares `MachThread`.

## Integration Points
The class is registered with `DNBArchProtocol` for CPU types ARM64 and ARM64_32. `MachThread` delegates architecture-specific behavior here, and LLDB register descriptions are produced from its static register-info tables.

## Risks
The `SME` struct owns a dynamic ZA vector sized from runtime CPU feature data, which makes raw context serialization more complex than plain Mach structs. `State::GetError(e_regSetALL)` combines errors with bitwise OR, which is compact but can obscure which register set failed. Watchpoint state fields are noted as needing atomic updates but are plain members. The declaration exposes many helper methods, increasing the chance of inconsistent use from implementation changes.

## Test and Build Signals
Build tests need ARM64-specific Mach thread-state availability and fallback `sme_thread_status.h` coverage. API-level tests should verify register-set counts, valid/invalid cache state transitions, watchpoint alignment output, save/restore IDs, and feature-gated SVE/SME register availability.
