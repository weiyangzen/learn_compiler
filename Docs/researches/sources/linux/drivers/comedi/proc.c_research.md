# Research: sources/linux/drivers/comedi/proc.c

## Purpose
This file implements the `/proc/comedi` status view for the Comedi subsystem. It reports the Comedi release, the set of attached devices, and the set of registered low-level drivers with their board names.

## Important APIs/data structures
- `comedi_read(struct seq_file *m, void *v)` is the seq-file show routine.
- `comedi_proc_init()` creates the proc entry.
- `comedi_proc_cleanup()` removes the proc entry.
- It traverses global subsystem state such as `comedi_drivers`, `comedi_drivers_list_lock`, and device minors resolved via `comedi_dev_get_from_minor()`.

## Control flow
When `/proc/comedi` is read, `comedi_read()` first prints a version header and output format hint. It then iterates all possible Comedi minors, acquires each device’s attach read lock, and emits a line for attached devices. After that it locks the global driver list and prints each registered driver plus either all advertised board names or the driver name alone. Initialization simply calls `proc_create_single()`, while cleanup removes the proc entry.

## Dependencies
- Depends on Comedi core globals and device-reference helpers.
- Uses procfs and seq-file APIs from the kernel.
- Uses the attach lock and driver-list mutex to stabilize shared subsystem state during printing.

## Integration points
- Integrates with subsystem init/cleanup code elsewhere through `comedi_proc_init()` / `comedi_proc_cleanup()`.
- Exposes diagnostic state to user space through a standard procfs text interface.

## Risks
- The output format is informal and meant for humans; any userspace parser depending on exact spacing is brittle.
- The driver-name/board-name traversal uses pointer arithmetic based on `driv->offset`; bad metadata in a low-level driver could produce invalid board-name output.
- It only lists attached devices, so devices that exist but are unattached remain invisible here.

## Test/build signals
- Positive runtime signal: `/proc/comedi` exists and prints either attached devices or `no devices`.
- Failure signal: `comedi_proc_init()` logs a warning if proc entry creation fails.
- Build signal: the file is small and depends primarily on procfs/seq-file availability and Comedi core symbols.
