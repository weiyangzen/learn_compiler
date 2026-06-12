# Research: sources/linux/drivers/acpi/apei/ghes.c

## Purpose
This is the main Generic Hardware Error Source implementation for APEI firmware-first error handling. It instantiates GHES devices from HEST entries, reads CPER status blocks, routes standard sections to kernel subsystems, defers unsafe work out of NMI-like contexts, and manages vendor and CXL side channels.

## Important APIs/data structures
- `struct ghes` instances wrap one HEST generic error source, its mapped status address, timer/IRQ state, and scratch estatus buffer.
- `ghes_read_estatus()`, `ghes_clear_estatus()`, `ghes_proc()`, and `ghes_do_proc()` are the central processing steps.
- `ghes_estatus_pool`, cache lists, `ghes_estatus_llist`, and IRQ work support deferred processing from SEA/NMI/SDEI contexts.
- Exported integration APIs include vendor record notifier registration, CXL CPER work registration/FIFO access, `ghes_get_devices()`, and the GHES memory error report chain.

## Control flow
- `acpi_ghes_init()` initializes SDEI support, checks HEST/GHES disable state, initializes NMI deferred-processing context, and registers the GHES platform driver.
- `ghes_probe()` validates notification type and block size, creates a `struct ghes`, wires up the relevant delivery method, adds the device to tracking lists, and immediately processes any pending error.
- `ghes_proc()` reads a CPER status block, panics on fatal severity, suppresses duplicate prints via the estatus cache, dispatches section handlers, and clears the firmware status block.
- `ghes_do_proc()` routes memory sections to memory failure and report chains, PCIe sections to AER, ARM sections to ARM-specific parsing, CXL sections to dedicated work FIFOs, and everything else to deferred vendor/non-standard handling.
- NMI/SEA/SDEI delivery paths queue copied estatus blocks into a lockless list and use `irq_work` to run full handlers later in IRQ context.

## Dependencies
- Heavy dependencies on ACPI/APEI/CPER helpers, fixmap-based physical copying, genalloc, notifier chains, task work, AER, memory failure, RAS logging, CXL event types, SDEI, NMI infrastructure, and platform devices.
- Runtime behavior also depends on HEST device enumeration from `hest.c`.

## Integration points
- Consumes platform devices created from HEST generic entries.
- Exports vendor notifier and CXL FIFO APIs for secondary consumers like `ghes-nvidia.c` and CXL core code.
- Feeds memory errors into architecture hooks and EDAC/RAS consumers through notifier chains and exported device lists.

## Risks
- This file bridges many execution contexts, so races around IRQ/NMI delivery, duplicate suppression, and device removal are a central complexity.
- It trusts firmware CPER blocks enough to parse them after header validation; malformed or inconsistent section contents can still limit recovery.
- Fatal errors intentionally panic after clearing status, so misclassified severity from firmware has system-wide consequences.

## Test/build signals
- Successful initialization is logged through `acpi_ghes_init()` messages describing whether firmware-first mode was enabled via APEI bit and/or `_OSC`.
- Probe-time warnings clearly identify unsupported notification mechanisms, bad block lengths, IRQ registration failures, and mapping issues.
- Runtime signals include CPER printouts, deferred CXL work scheduling, AER recovery queueing, and memory-failure actions.
