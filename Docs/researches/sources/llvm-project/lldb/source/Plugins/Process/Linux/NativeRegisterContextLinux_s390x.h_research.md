# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_s390x.h

## Purpose
This header declares the s390x Linux native register context. It exposes LLDB register APIs and the architecture-specific hardware watchpoint interface.

## Important APIs/data structures
`NativeRegisterContextLinux_s390x` derives from `NativeRegisterContextLinux`. It declares register-set enumeration, individual/all-register access, direct register-value overrides as unsupported hooks, GPR/FPR read/write, and all watchpoint operations. Private `RegInfo` records register index ranges, while `m_regs`, `m_fp_regs`, and `m_watchpoint_addr` store cached register/watchpoint state.

## Control flow
The class contract uses explicit register classification helpers and low-level user-area access helpers. Watchpoint methods are part of the public override set because the thread layer calls the register context for hardware watchpoint setup, clearing, hit checks, and address queries.

## Dependencies
It depends on `NativeRegisterContextLinux`, `RegisterContext_s390x`, `lldb-s390x-register-enums.h`, and `<asm/ptrace.h>`. The declaration is gated to `__s390x__` Linux builds.

## Integration points
The `.cpp` implementation instantiates this class from the architecture factory. It integrates with `NativeThreadLinux` watchpoint APIs and with Linux user-area ptrace operations.

## Risks
The class exposes a single cached watchpoint address, matching the implementation's one-watchpoint model. Any expansion to multiple watchpoints would require changing both public behavior and private state. Direct `DoReadRegisterValue`/`DoWriteRegisterValue` are declared but unsupported in the implementation, so callers must use the higher-level register APIs.

## Test/build signals
Compilation on s390x validates system ptrace type availability. Runtime watchpoint tests should verify vacancy, hit, clear, and out-of-range index behavior.
