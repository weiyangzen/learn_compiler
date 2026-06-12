# Research: sources/linux/drivers/acpi/ec.c

## Purpose
This is the core ACPI Embedded Controller driver. It discovers EC devices from ECDT or namespace `PNP0C09`, performs byte-level EC transactions over the command/data ports, exposes the global `first_ec` interface used by other ACPI code, and turns EC SCI/GPE activity into queued `_Qxx` event handling.

## Important APIs/Data Structures
- `struct acpi_ec` is the central runtime object: I/O port addresses, GPE or GPIO IRQ identity, transaction state, query/event counters, wait queue, mutex, spinlock, and work items.
- `struct transaction` models one EC command exchange with write/read buffers, cursor indices, completion flags, and spurious interrupt counting.
- `struct acpi_ec_query_handler` binds a query byte to either an ACPI handle (`_Qxx`) or a custom callback.
- Exported interfaces include `ec_read()`, `ec_write()`, `ec_transaction()`, `ec_get_handle()`, `acpi_ec_add_query_handler()`, `acpi_ec_remove_query_handler()`, `acpi_ec_block_transactions()`, `acpi_ec_unblock_transactions()`, `acpi_ec_register_opregions()`, and sleep-related helpers such as `acpi_ec_flush_work()` and `acpi_ec_dispatch_gpe()`.
- `acpi_ec_space_handler()` is the ACPI OpRegion backend for `ACPI_ADR_SPACE_EC`.

## Control Flow
- Early boot can create a provisional EC from ECDT through `acpi_ec_ecdt_probe()`. Later namespace probing in `acpi_ec_probe()` either reuses that boot EC or allocates/parses a new one with `ec_parse_device()`.
- `acpi_ec_setup()` installs handlers via `ec_install_handlers()`: address-space handler first, then optional `_REG`, query-method registration, and either a GPE handler or GPIO IRQ handler. Once complete it enables query/event processing.
- Normal command execution flows through `acpi_ec_transaction()` -> `acpi_ec_transaction_unlocked()` -> `ec_poll()` -> `advance_transaction()`. The state machine writes the command, streams write bytes when `IBF` clears, reads response bytes when `OBF` sets, and marks poll/complete transitions.
- Interrupt-side progress uses `acpi_ec_gpe_handler()` or `acpi_ec_irq_handler()`, both funneled into `acpi_ec_handle_interrupt()` and `clear_gpe_and_advance_transaction()`.
- SCI events trigger `acpi_ec_submit_event()`, queue `acpi_ec_event_handler()`, issue EC `QUERY`, look up the query handler, and queue `_Qxx` work on `ec_query_wq` through `acpi_ec_event_processor()`.
- Suspend/resume paths switch between interrupt-driven and polling/noirq modes, optionally freeze events, and support s2idle wake handling in `acpi_ec_dispatch_gpe()`.

## Dependencies
- ACPICA services: namespace walking, `_GPE`, `_GLK`, `_REG`, ECDT access, address-space handler registration, GPE enable/disable/status APIs, and ACPI notify/query evaluation.
- Kernel facilities: platform driver framework, raw port I/O (`inb`/`outb`), workqueues, wait queues, mutexes, spinlocks, DMI quirks, PM hooks, and resource reservation.
- `internal.h` supplies `struct acpi_ec`, event-state enums, and cross-file declarations.

## Integration Points
- Other ACPI code uses `first_ec` and the exported `ec_*` functions for direct EC access.
- ACPI OpRegions targeting EC space are serviced through `acpi_ec_space_handler()`.
- EC query notifications integrate with AML `_Qxx` methods and optional custom handlers registered by other drivers.
- System suspend-to-idle wake logic relies on `acpi_ec_mark_gpe_for_wake()`, `acpi_ec_set_gpe_wake_mask()`, and `acpi_ec_dispatch_gpe()`.
- Probe completion clears ACPI dependency links with `acpi_dev_clear_dependencies()` so dependent devices can continue probing.

## Risks
- The transaction engine is concurrency-sensitive: command state, reference counts, and event masking depend on correct mutex/spinlock boundaries.
- Firmware timing is inconsistent, so the `ec_event_clearing` policy and guard logic are heuristic; wrong assumptions can drop or duplicate EC events.
- ECDT vs DSDT mismatches are common enough to need DMI quirks for port swapping, GPE trust, stale-event clearing, and wake suppression.
- Failure to install an event handler is tolerated, which preserves functionality via polling but can degrade responsiveness and hide platform bugs.

## Test/Build Signals
- Built when `CONFIG_ACPI_EC` is enabled; `internal.h` provides stubs when it is disabled.
- Module parameters (`ec_delay`, `ec_max_queries`, `ec_busy_polling`, `ec_polling_guard`, `ec_event_clearing`, `ec_storm_threshold`, `ec_freeze_events`, `ec_no_wakeup`) are operational tuning and diagnostic signals.
- Runtime logging reports chosen I/O ports, GPE/IRQ wiring, boot source (ECDT vs DSDT), stale-event clearing, and event-clearing mode.
- No unit tests exist in-file; practical validation is successful EC OpRegion access, correct `_Qxx` dispatch, and clean suspend/resume behavior on affected hardware.
