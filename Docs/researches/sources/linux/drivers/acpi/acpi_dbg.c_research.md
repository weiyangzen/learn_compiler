# Research: sources/linux/drivers/acpi/acpi_dbg.c

## Purpose
This file implements the userspace I/O bridge for the ACPICA AML debugger. It exposes a debugfs file, marshals debugger input/output through circular buffers, and manages the ACPICA debugger thread lifecycle.

## Important APIs/Data Structures
`struct acpi_aml_io` holds wait queues, flags, user counts, a mutex, the debugger thread pointer, in/out buffers, their `struct circ_buf` descriptors, and the ACPICA callback/context. Important routines include buffer lock helpers, `acpi_aml_write_log()`, `acpi_aml_read_cmd()`, `acpi_aml_create_thread()`, file operations (`open`, `release`, `read`, `write`, `poll`), and module init/exit. `acpi_aml_debugger` is the `struct acpi_debugger_ops` registered with ACPI core.

## Control Flow
`acpi_aml_init()` initializes the I/O state, creates debugfs file `acpidbg`, and registers debugger callbacks. On first reader open, `acpi_aml_open()` initializes the ACPICA debugger, marks the interface opened, and resets both circular buffers. Writers are refused until the debugger thread is ready. Kernel-side ACPICA callbacks write logs to the output ring and read command bytes from the input ring, sleeping on the shared wait queue when necessary. `acpi_aml_create_thread()` spawns a kthread that runs the ACPICA debugger callback. Close of the active reader marks the interface closed, wakes blocked parties, waits for outstanding readers/writers and debugger usages to drain, terminates the debugger, and resets open/closed flags.

## Dependencies
The file depends on debugfs, ACPICA debugger registration hooks from ACPI core, waitqueues, kthreads, and circular-buffer synchronization primitives.

## Integration Points
Userspace integrates via `/sys/kernel/debug/acpi/acpidbg`. ACPICA integrates through the registered `acpi_debugger_ops`, which redirect `acpi_os_printf()`, command reads, and debugger thread creation into this file.

## Risks
The state machine is subtle: flags separately model opened/closed/busy directions, and transitions span userspace and kernelspace. Ring-buffer access relies on manual memory barriers. Only one active reader can own debugger startup, so tooling must obey that exclusivity model. Shutdown races are explicitly handled, but any regression there can deadlock closes or leave ACPICA callbacks running against a closed interface.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_DEBUGGER_USER` and `DEBUG_FS`, producing module `acpi_dbg`. Runtime signals are successful debugfs creation, ACPICA debugger registration, exclusive-reader enforcement, readable/writable `poll()` behavior, and clean teardown with no stuck users on close or module unload.
