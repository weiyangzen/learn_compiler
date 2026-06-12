# Research: sources/linux/arch/x86/entry/entry_64_fred.S

## Purpose
Defines the raw x86 FRED assembly entrypoints for user and kernel events, plus the KVM helper that fabricates a FRED-style stack frame when VMX injects IRQ or NMI handling into the host.

## Important APIs/Data Structures
The core macros are `FRED_ENTER` and `FRED_EXIT`, which save general registers and pass a `pt_regs` pointer in `%rdi`. Exported symbols are `asm_fred_entrypoint_user`, `asm_fred_entrypoint_kernel`, `asm_fred_exit_user`, and `asm_fred_entry_from_kvm`.

## Control Flow
The user entrypoint is page-aligned because FRED user delivery derives RIP from `IA32_FRED_CONFIG & ~0xfff`; it saves registers, calls `fred_entry_from_user`, restores registers, and returns with `ERETU`, with an exception-table fixup for failed `ERETU`. The kernel entrypoint is placed at user-entrypoint plus 256 bytes, calls `fred_entry_from_kernel`, and returns with `ERETS`. The KVM path builds an artificial 64-byte FRED frame on the current task stack, pushes a full register frame, calls `__fred_entry_from_kvm`, and uses `ERETS` when FRED is active.

## Dependencies
Depends on FRED architectural constants from `asm/fred.h`, shared register-save macros from `calling.h`, and optional KVM support guarded by `CONFIG_KVM_INTEL`. It also depends on objtool unwind hints being manually re-established around `ERETS`.

## Integration Points
Hands control to `entry_fred.c` for all policy and dispatch. The KVM symbol is exported for KVM so virtualization code can re-enter the host through the same FRED-aware machinery without duplicating stack-frame construction.

## Risks
FRED has stricter layout rules than classic IDT entry, so alignment, synthetic frame layout, and choice of `ERETU` versus `ERETS` must remain exact. The KVM helper is especially sensitive because it emulates architectural behavior by hand and must preserve the host ABI and unwinder expectations.

## Test/Build Signals
Build signals are successful assembly with FRED-enabled toolchains and correct unwind metadata despite `ERETU/ERETS`. Runtime signals are successful user and kernel FRED delivery, correct KVM-host IRQ/NMI re-entry, and clean recovery through the `ERETU` fixup path if return faults occur.
