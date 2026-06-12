# Research: sources/linux/arch/arm/kernel/entry-armv.S

## Purpose
Implements the ARMv[3-7]-style low-level exception vectors, exception entry/exit frames, abort/IRQ/FIQ/undefined handlers, context switch glue, and kuser helper page.

## Important APIs/Data Structures
Exports numerous labels including `__dabt_svc`, `__irq_svc`, `__und_*`, `ret_from_exception`, `__switch_to`, vector entry stubs, and kuser helpers like `__kuser_cmpxchg` and `__kuser_get_tls`. Uses `pt_regs`/`svc_pt_regs` offsets from `entry-header.S` and processor callback slots such as `PROCESSOR_DABT_FUNC`.

## Control Flow
Macros build exception frames, switch to the IRQ stack when needed, call processor-specific abort helpers, and route control to C handlers like `generic_handle_arch_irq`, `bad_mode`, or undefined-instruction hooks. User and SVC-mode variants restore different state and converge on `ret_from_exception`. Later sections define the vector table contents and user-mapped kuser helper implementations for cmpxchg, barriers, and TLS.

## Dependencies
Depends heavily on `entry-header.S` macros, processor glue headers, unwind metadata, TLS helpers, user-access assembly helpers, and optional tracing/KASAN/probes features.

## Integration Points
This is the central assembly boundary between hardware exceptions and the rest of the ARM kernel. It feeds C abort handlers, scheduler context switching, syscall return paths, and user-visible kuser helper addresses.

## Risks
This file is extremely sensitive to register layout, CPSR mode handling, and configuration-specific macros. Small mistakes break interrupts, abort recovery, or userspace ABI in ways that are often catastrophic and hard to debug.

## Test/Build Signals
Build-time signals are successful assembly against generated offsets and config macros. Runtime validation comes from correct exception handling, context switching, and expected kuser helper behavior under stress.
