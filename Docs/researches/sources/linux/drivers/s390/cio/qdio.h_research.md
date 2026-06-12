# Research: sources/linux/drivers/s390/cio/qdio.h

## Purpose
`qdio.h` is the private header for s390 QDIO queueing. It defines IRQ state, SLSB states, SIGA/QEBSM helpers, queue and device-private data structures, performance counters, and internal prototypes shared by QDIO source files.

## Important APIs and Data Structures
- Defines `enum qdio_irq_states`, SLSB owner/type/state constants, SIGA function constants, and CIW types for establish/activate queues.
- Provides inline assembly helpers `do_sqbs()` and `do_eqbs()` for QEBSM buffer state manipulation.
- Defines `struct qdio_q`, `struct qdio_irq`, `struct qdio_dev_perf_stat`, and `struct qdio_queue_perf_stat`.
- Provides helpers/macros for queue iteration, buffer-number wraparound, thin-interrupt detection, performance accounting, and IRQ delivery.

## Control Flow
- Header inlines directly manipulate hardware-visible buffer state through SQBS/EQBS.
- `qdio_deliver_irq()` gates poll callback invocation with the `QDIO_IRQ_DISABLED` bit and counts discarded interrupts.
- Iteration macros drive setup, debug, and main queue processing loops.

## Dependencies
- Depends on s390 QDIO, SCHID, debug, page, and CHSC definitions.
- Shared by `qdio_main.c`, `qdio_setup.c`, `qdio_debug.c`, and `qdio_thinint.c`.

## Integration Points
- `struct qdio_irq` is stored in `cdev->private->qdio_data`.
- Upper-layer QDIO users interact with exported APIs implemented in `qdio_main.c`, while internal files share this header for state layout.
- Thin interrupt and debugfs support use fields and helpers from this header.

## Risks
- Inline assembly register constraints for SQBS/EQBS are hardware-critical.
- Cacheline alignment of `struct qdio_q` and `struct qdio_dev_perf_stat` is performance-sensitive.
- `qdio_deliver_irq()` couples interrupt suppression and polling; incorrect bit handling can lose or duplicate upper-layer polls.

## Test/Build Signals
- Build must cover all QDIO objects together to catch struct/prototype drift.
- Runtime signals include correct SLSB transitions, QEBSM enablement, performance counters, thin interrupt delivery, and queue poll callbacks under load.
