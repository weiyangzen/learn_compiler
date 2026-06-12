# Research: sources/linux/arch/m68k/math-emu/fp_entry.S

## Purpose
This file is the trap entry and register-access layer for the software FPU emulator on m68k.

## Important APIs/Data Structures
The top-level exported entry point is `fpu_emu`. Additional exported helpers are `fp_get_data_reg`, `fp_put_data_reg`, `fp_get_addr_reg`, and `fp_put_addr_reg`, plus the access-fault recovery labels `fp_err_ua1` and `fp_err_ua2`. The file relies on saved-register stack layout macros such as `PT_OFF_D0` and `FPS_PC`.

## Control Flow
`fpu_emu` saves integer state, obtains the current task, adjusts the saved PC layout for 040/060 exception frames when needed, and calls `fp_scan` to emulate a single instruction. If emulation succeeds, it returns through `ret_from_exception`; otherwise it currently still returns after leaving room for future signal handling. Access faults during user-memory operand fetches branch to `fp_err_ua1`/`fp_err_ua2`, repair the stack, and call `fpemu_signal(SIGSEGV, SEGV_MAPERR, fault_addr)`. On 68060 systems an extra trace-signal path is injected for debugged tasks. The register get/put helpers use jump tables to read or write saved data and address registers from the trap frame or live registers, matching whatever decode logic requested.

## Dependencies
Dependencies include generic m68k entry macros, task-current lookup helpers, exception-frame offsets, `fp_scan` from `fp_scan.S`, and `fpemu_signal` from elsewhere in the emulator support stack.

## Integration Points
This is the entry point wired into the m68k exception machinery for unimplemented or trapped FPU operations. Every decode macro that needs to fetch or update general registers integrates through the helper entry points in this file.

## Risks
Trap-frame layout handling is architecture-specific and split by CPU family, so any mistake in the saved-PC adjustments or register-offset tables will corrupt returns from exceptions. The user-access error labels assume a precise stack shape created by the decode path. Because some get/put helpers read from the saved frame and others from live registers, consumers must call them only in the documented contexts.

## Test/Build Signals
Build signal: successful assembly with the correct architecture offsets and linkage to `fp_scan`. Runtime signals are correct exception return, accurate register updates during emulation, and proper SIGSEGV/SIGTRAP delivery on operand faults or trace conditions.
