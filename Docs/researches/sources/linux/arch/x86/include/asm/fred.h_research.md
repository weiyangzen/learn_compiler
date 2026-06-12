# Research: sources/linux/arch/x86/include/asm/fred.h

## Purpose
Declares x86 FRED entry/return instructions, frame structures, configuration macros, and entry helpers for CPUs using Flexible Return and Event Delivery instead of legacy IDT delivery.

## Important APIs/Data Structures
- Exported or inline routines: `asm_fred_entrypoint_user`, `asm_fred_entrypoint_kernel`, `asm_fred_entry_from_kvm`, `fred_entry_from_user`, `fred_entry_from_kernel`, `__fred_entry_from_kvm`, `cpu_init_fred_exceptions`, `cpu_init_fred_rsps`, `fred_complete_exception_setup`, `fred_event_data`, `fred_entry_from_kvm`, `fred_sync_rsp0` (plus 1 more in the file)
- Key data structures: structs `fred_info`, `fred_frame`, `pt_regs`, `fred_ss`.
- Important macros/constants: `ASM_X86_FRED_H`, `ERETS`, `ERETU`, `FRED_STACK_FRAME_RSP_MASK`, `FRED_CONFIG_REDZONE_AMOUNT`, `FRED_CONFIG_REDZONE`, `FRED_CONFIG_INT_STKLVL`, `FRED_CONFIG_ENTRYPOINT`

## Control Flow
Hardware enters via FRED entrypoints, assembly populates `struct fred_frame` / `struct pt_regs`, C handlers inspect `fred_info`, and setup helpers program exception entry, stack levels, and RSP0 synchronization.

## Dependencies
- Direct includes: `<linux/const.h>`, `<asm/asm.h>`, `<asm/msr.h>`, `<asm/trapnr.h>`, `<linux/kernel.h>`, `<linux/sched/task_stack.h>`, `<asm/ptrace.h>`.
- Build signal from the file itself: approximately 119 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by entry code, low-level trap/interrupt dispatch, and KVM handoff paths when FRED is enabled; falls back to stubs on non-FRED builds.

## Risks
This header defines the low-level contract between hardware-delivered FRED frames, assembly entry points, and C handlers. Any layout drift breaks interrupt entry and may only appear on FRED-capable systems.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
