# Research: sources/linux/arch/s390/pci/pci_insn.c

## Purpose
Wraps the s390 PCI instructions behind Linux-style helper functions that translate condition codes,
retry busy responses, and choose between function-handle and MIO access paths.

## Important APIs/Data Structures
Important APIs are `zpci_mod_fc()`, `zpci_refresh_trans()`, `zpci_set_irq_ctrl()`, `__zpci_load()`,
`zpci_load()`, `__zpci_store()`, `zpci_store()`, `__zpci_store_block()`, `zpci_write_block()`, and
`zpci_barrier()`. The file also defines the packed `struct zpci_err_insn_data` used for structured
debug logging.

## Control Flow
Most helpers follow the same pattern: issue a single inline assembly instruction, retry on busy
condition code `2` with a short delay, log the first retry and any final failure, then map platform
status into Linux error codes. Public load/store helpers branch on the `have_mio` static key so the
same higher-level API works for either direct MIO addresses or function-handle based translations.

## Dependencies
Depends on low-level s390 architecture headers for facilities, exception tables, processor macros,
and PCI I/O address metadata. It also depends on zPCI debug logging and the static key declaring
whether MIO is available.

## Integration Points
This file is a fundamental implementation dependency for the rest of the zPCI stack: IRQ setup, MMIO
syscalls, DMA translation refresh, and function control all call into it. The exported symbols are
the architecture abstraction used by higher-level zPCI management code.

## Risks
Risks include subtle condition-code handling, exception-table coverage around faulting instructions,
and mismatched error translation when platform status meanings change. Because the file hides MIO
versus function-handle differences, a bad `have_mio` state or malformed I/O map entry would break
many unrelated callers.

## Test/Build Signals
Build signals are the many `EXPORT_SYMBOL_GPL()` declarations and the direct use of s390 `.insn`
encodings, so compilation already proves substantial architecture coupling. Runtime validation is
inherently hardware-backed rather than self-tested.
