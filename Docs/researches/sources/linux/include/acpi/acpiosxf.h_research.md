# Research: sources/linux/include/acpi/acpiosxf.h

## Purpose
`acpiosxf.h` declares the ACPICA OS Services Layer interface: functions the host OS must provide so ACPICA can initialize, find tables, allocate memory, synchronize, schedule work, access hardware, print/debug, and enumerate files or tables.

## Important APIs/data structures
Important types and constants include `acpi_execute_type`, `ACPI_NO_UNIT_LIMIT`, `ACPI_MUTEX_SEM`, `ACPI_SIGNAL_FATAL`, `ACPI_SIGNAL_BREAKPOINT`, and `struct acpi_signal_fatal_info`. The prototypes cover initialization, root pointer discovery, table overrides, locks, raw locks, semaphores, mutexes, allocation, physical mapping, caches, interrupt handlers, thread execution, sleeps/stalls, I/O ports, physical memory, PCI config space, readability/writability checks, timers, sleep entry, formatted output, debugger command flow, table retrieval, and directory iteration.

## Control flow
ACPICA calls into these functions whenever it needs OS-owned services. The typical flow is subsystem initialization calling `acpi_os_initialize()`, table discovery via `acpi_os_get_root_pointer()` and override hooks, synchronization object creation, table/memory mapping, event work scheduling through `acpi_os_execute()`, and hardware access through port/memory/PCI helpers.

## Dependencies
The header includes `platform/acenv.h` and `actypes.h`, and depends on many ACPICA callback and scalar types such as `acpi_status`, `acpi_physical_address`, `acpi_spinlock`, `acpi_semaphore`, `acpi_mutex`, `acpi_osd_handler`, `acpi_osd_exec_callback`, `struct acpi_table_header`, and `struct acpi_pci_id`. `ACPI_USE_ALTERNATE_PROTOTYPE_*` macros allow an environment to replace individual signatures.

## Integration points
This is the contract between ACPICA core and Linux's OSL implementation. It integrates ACPI with Linux memory allocation, I/O mapping, interrupts, workqueues/threads, timers, console/debug output, table override mechanisms, and PCI configuration access.

## Risks
OSL semantics must match ACPICA expectations exactly: blocking rules, timeout handling, lock interrupt state, mapping lifetimes, and width-specific I/O accesses are all correctness-critical. Alternate prototypes can diverge from standard declarations if not coordinated. Misimplemented table override or physical mapping can corrupt early ACPI initialization.

## Test/build signals
Build signals include successful compilation without conflicting OSL prototypes and with any intended `ACPI_USE_ALTERNATE_PROTOTYPE_*` definitions. Runtime signals include successful ACPICA initialization/termination, table loading, interrupt handler installation, event work completion, memory/port/PCI access, and debugger/output operation when enabled.
