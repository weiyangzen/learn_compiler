# Research: sources/linux/arch/um/kernel/irq.c

## Purpose
- Implements UML's FD-backed interrupt core, including registration, epoll-driven dispatch, suspend/resume handling, dynamic IRQ allocation, and time-travel event integration.

## Important APIs/Data Structures
- Key types include declared structs `irq_reg`, `irq_entry`.
- Primary callable surface includes `irq_io_loop`, `irq_event_handler`, `irq_do_timetravel_handler`, `irq_do_pending_events`, `_sigio_handler`, `sigio_handler`, `remove_irq_entry`, `update_irq_entry`.
- Important constants/macros include `irq_stats`, `normal_irq_set_wake`.
- Exported symbols are `free_irq_by_fd`, `deactivate_fd`, `um_free_irq`, `um_request_irq`, `um_request_irq_tt`.

## Control Flow
- Registration paths allocate or reuse an `irq_entry`, attach one or more `irq_reg` slots to a watched FD, and program epoll/signals so the host process wakes when that descriptor becomes readable or writable.
- `sigio_handler()` and `_sigio_handler()` are the main dispatch loops: they pull epoll results, map them back to `irq_entry` objects, and drive `sigio_reg_handler()` and `irq_io_loop()` to invoke `do_IRQ()` or `generic_handle_irq()`.
- Suspend/resume and time-travel paths add another layer of deferral, where pending events are recorded while IRQs are suspended and replayed once normal dispatch is allowed again.

## Dependencies
- It directly includes `linux/cpumask.h`, `linux/hardirq.h`, `linux/interrupt.h`, `linux/kernel_stat.h`, `linux/module.h`, `linux/sched.h`, `linux/seq_file.h`, `linux/slab.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- This file is the core interrupt runtime for UML; every FD-backed device driver ultimately depends on its registration, dispatch, and deactivation helpers.
- It integrates the generic Linux IRQ subsystem, host epoll/signal handling, and the optional external time-travel scheduler exposed through `linux/time-internal.h`.
- The exported symbols are the architecture contract used by drivers such as `xterm_kern.c`, `vfio_kern.c`, and the networking backends.

## Risks
- Reentrancy and pending-bit bookkeeping are central here; a small logic error can drop interrupts, spin forever on a hot FD, or recurse into handlers unexpectedly.
- The FD/IRQ association is mutable while epoll still holds back-pointers, so teardown ordering must remain exact to avoid use-after-free conditions.
- Time-travel mode intentionally bends normal dispatch ordering, which makes suspend windows and pending-event replay a high-risk area for subtle regressions.

## Test/Build Signals
- Link-time visibility is signaled by exports `free_irq_by_fd`, `deactivate_fd`, `um_free_irq`, `um_request_irq`, `um_request_irq_tt`.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
