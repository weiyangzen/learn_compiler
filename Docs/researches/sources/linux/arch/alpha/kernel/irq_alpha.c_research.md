# Research: sources/linux/arch/alpha/kernel/irq_alpha.c

## Purpose
This file implements the main Alpha interrupt/trap entry handler in C and shared architecture-level interrupt initialization. It decodes PAL-provided interrupt types, routes them to the right subsystem, provides the performance-counter hook, initializes ISA DMA state, and formats generic machine-check summaries.

## Important APIs/Data Structures
- `do_entInt()`: primary C interrupt handler reached from `entry.S`.
- `perf_irq`: function pointer hook for performance-counter interrupts, initialized to `dummy_perf`.
- `common_init_isa_dma()`: resets DMA1/DMA2 controller state.
- `init_IRQ()`: installs the interrupt entry and calls the platform machine vector’s `init_irq`.
- `process_mcheck_info()`: generic machine-check summary/expected-fault handling.
- `init_rtc_irq()`: registers the per-CPU RTC/timer interrupt.
- Optional exported `__min_ipl` for broken hardware IRQ-mask handling.

## Control Flow
`do_entInt()` disables local interrupts, then switches on the PAL interrupt `type`: type 0 is IPI, 1 is RTC, 2 is machine check via `alpha_mv.machine_check`, 3 is device interrupt via `alpha_mv.device_interrupt`, and 4 is performance monitoring via `perf_irq`. Machine-check summary processing first checks whether the fault was expected for probing; if so it clears the expectation/taken flags and returns without reporting. Unexpected machine checks print the machine name, vector, PC, PAL code-derived reason string, and optionally full register/logout dumps. `init_IRQ()` installs the `entInt` handler before invoking platform-specific IRQ setup because some platforms can generate interrupts during init.

## Dependencies
- Machine vector callbacks and platform hooks from `<asm/machvec.h>`.
- DMA register definitions from `<asm/dma.h>`.
- Perf and machine-check structures from `<asm/perf_event.h>` and `<asm/mce.h>`.
- Generic IRQ helpers from `"irq_impl.h"` and `"proto.h"`.

## Integration Points
- Called directly from `entry.S` trap entry.
- Dispatches into platform-specific interrupt and machine-check handlers selected by `alpha_mv`.
- `process_mcheck_info()` is reused by chipset files such as `core_tsunami.c` and `core_wildfire.c`.
- Exports `perf_irq` and optionally `__min_ipl` to other kernel code/modules.

## Risks
- Interrupt-type decoding is PAL ABI-specific; a mismatch would route traps incorrectly.
- The handler intentionally does not re-enable local interrupts during processing due to PALcode issues on some systems.
- Expected machine-check suppression depends on per-CPU state set by probing code; stale flags could hide real faults or mis-handle probe failures.
- Reason decoding is table-based and only partially platform-specific.

## Test/Build Signals
- Build signals: must link against Alpha machine-vector callbacks and trap entry symbols.
- Runtime signals: timer registration failure logs, machine-check reason strings, and dummy perf interrupt warnings if no real handler is installed.
- No unit tests exist; validation is interrupt bring-up, timer delivery, and correct machine-check reporting across Alpha platforms.
