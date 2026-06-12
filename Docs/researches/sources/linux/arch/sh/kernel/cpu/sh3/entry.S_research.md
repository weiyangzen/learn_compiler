# Research: sources/linux/arch/sh/kernel/cpu/sh3/entry.S

## Purpose
This assembly file contains the SH-3 low-level exception and syscall entry paths, including MMU fault stubs, address-error handling, BIOS debugger handoff, and register restore helpers used by both exception return and suspend/resume code.

## Important APIs/data structures
- Entry labels such as `tlb_miss_load`, `tlb_miss_store`, `initial_page_write`, `tlb_protection_violation_*`, `address_error_*`: vector targets for MMU and address-fault handling.
- `restore_regs`: shared register-restore routine that rebuilds CPU state from the exception stack frame.
- Constants like `OFF_R0`, `OFF_PC`, `OFF_SR`, `OFF_TRA`: stack-layout contract used by ptrace and trap code.
- External control transfers to `handle_tlbmiss`, `do_page_fault`, `do_address_error`, and `ret_from_exception`.

## Control flow
- For MMU-enabled builds, TLB miss and protection-violation entries branch into common handlers that fetch the fault address and call C helpers.
- On successful `handle_tlbmiss()`, control returns directly; otherwise execution falls into `call_do_page_fault` and ultimately resumes through `ret_from_exception`.
- Address errors jump straight to `do_address_error` with the fault address and register frame.
- `restore_regs` reconstructs the banked and unbanked register state and is reused by debugger and suspend/resume flows.
- Optional `sh_bios_handler` unwinds the stack and jumps to the BIOS debug vector in `CONFIG_SH_STANDARD_BIOS` builds.

## Dependencies
- SH ABI stack layout definitions in `<asm/asm-offsets.h>` and related headers.
- C-side MMU and fault handlers, plus optional BIOS and KGDB support.
- Correct agreement with ptrace code on saved-register ordering.

## Integration points
- Exception vectors in `ex.S` point into several labels defined here.
- `swsusp.S` reuses `restore_regs` during hibernation resume.
- All syscall/fault return paths depend on the stack-frame contract implemented here.

## Risks
- This file is architecture-critical; small ordering or delay-slot mistakes can break exception return catastrophically.
- Comments explicitly note GNU assembler branch-rewrite hazards, indicating fragile control-flow layout.
- Any mismatch with ptrace or trap stack expectations can corrupt registers silently.

## Test/build signals
- Build signal is successful assembly with the selected MMU/debugger configuration.
- Runtime validation requires working page-fault handling, syscall return, and exception unwinding on SH-3 hardware.
- Suspend/resume and debugger features indirectly test the shared `restore_regs` path.

