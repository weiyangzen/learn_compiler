# Research: sources/linux/arch/mips/kernel/genex.S

## Purpose
This assembly file contains the low-level MIPS exception and interrupt entry paths. It provides generic exception-vector stubs, interrupt stack switching, vectored interrupt support, EJTAG/NMI handlers, and the `r4k_wait` idle primitive used by higher-level idle code.

## Important APIs/Data Structures
- Entry symbols include `except_vec3_generic`, `except_vec3_r4000`, `handle_int`, `except_vec4`, `except_vec_vi`, `except_vec_vi_handler`, `ejtag_debug_handler`, and `nmi_handler`.
- `r4k_wait` and the generated `skipover_*` prologues implement the idle-interrupt skipover mechanism.
- The file relies on stackframe macros such as `SAVE_ALL`, `SAVE_SOME`, `CLI`, `TRACE_IRQS_OFF`, and `ret_from_irq`.
- Shared data exports include `ejtag_debug_buffer`, `ejtag_debug_buffer_spinlock`, and `ejtag_debug_buffer_per_cpu`.

## Control Flow
- General exceptions read `CP0_CAUSE`, compute an index, and jump through `exception_handlers`.
- Normal interrupt entry saves state, switches to a per-CPU IRQ stack if needed, calls `plat_irq_dispatch`, then returns through `ret_from_irq`.
- Vectored interrupts use a small copied template at each vector slot, preserve an offset in `v0`, then dispatch via `vi_handlers`.
- Debug and NMI paths establish a safe exception frame, invoke `ejtag_exception_handler` or `nmi_exception_handler`, and return with `deret` or never return in the NMI case.

## Dependencies
- Pulls in MIPS register and stackframe macros from `<asm/asm.h>`, `<asm/asmmacro.h>`, `<asm/stackframe.h>`, and related headers.
- Depends on C-side symbols such as `irq_stack`, `plat_irq_dispatch`, `exception_handlers`, `vi_handlers`, and the debug/NMI helper routines.
- Shares the `r4k_wait` symbol with `idle.c`.

## Integration Points
- This is the architectural bridge between raw CPU exception vectors and the C interrupt/exception handlers.
- IRQ stack switching ties directly to `irq.c`'s `irq_stack[]` allocation.
- The exported vector symbols are patched or copied during trap initialization elsewhere in the MIPS trap setup code.

## Risks
- This is pre-C, privileged entry code; small calling-convention or register-save mistakes can corrupt all interrupt and exception handling.
- The vector entry bodies have strict size limits because they must fit hardware-reserved exception slots.
- Idle skipover logic depends on exact instruction placement and region sizing around `wait`.

## Test/Build Signals
- Assembler-time size assertions such as the idle-region check provide some structural safety.
- Runtime validation comes from successful exception dispatch, nested interrupt handling on IRQ stacks, EJTAG/NMI behavior, and CPUs resuming correctly from `wait`.
