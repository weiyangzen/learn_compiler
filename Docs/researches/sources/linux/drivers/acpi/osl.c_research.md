# Research: sources/linux/drivers/acpi/osl.c

## Purpose
`osl.c` is the Linux ACPI OS Services Layer. It implements the ACPICA-facing OS-dependent services for memory mapping, interrupts, deferred execution, semaphores, debugging hooks, resource-conflict enforcement, sleep preparation, and subsystem initialization/termination.

## Important APIs/Data Structures
The permanent mapping cache is built around `struct acpi_ioremap` and the global `acpi_ioremaps` list guarded by `acpi_ioremap_lock`.

Deferred execution uses `struct acpi_os_dpc` and the workqueues `kacpid_wq`, `kacpi_notify_wq`, and `kacpi_hotplug_wq`.

Important public entry points include:
- initialization/teardown: `acpi_os_initialize()`, `acpi_os_initialize1()`, `acpi_os_terminate()`
- memory mapping: `acpi_os_map_iomem()`, `acpi_os_unmap_iomem()`, `acpi_os_get_iomem()`, `acpi_os_map_generic_address()`
- I/O and memory access: `acpi_os_read_port()`, `acpi_os_write_port()`, `acpi_os_read_memory()`, `acpi_os_write_memory()`
- interrupt handling: `acpi_os_install_interrupt_handler()`, `acpi_os_remove_interrupt_handler()`
- deferred execution: `acpi_os_execute()`, `acpi_os_wait_events_complete()`, `acpi_hotplug_schedule()`
- synchronization and sleep hooks: semaphore helpers, `acpi_os_prepare_sleep()`, `acpi_os_enter_sleep()`

## Control Flow
Early initialization reserves ACPI-described hardware resources, discovers the ACPI root pointer, and pre-maps critical FADT generic addresses. `acpi_os_initialize1()` then allocates workqueues and initializes `_OSI` policy by calling `acpi_osi_init()`.

Memory mapping has two modes. Before permanent mappings are enabled, ACPICA table mapping falls back to early init helpers. After that, `acpi_os_map_iomem()` either reuses an existing cached mapping or creates a new `acpi_ioremap`, reference-counts it, and later drops it asynchronously through RCU work when the refcount reaches zero.

SCI interrupt setup validates that ACPICA only requests the FADT SCI GSI, translates it to a Linux IRQ, and registers a threaded handler. The handler delegates to ACPICA’s callback and updates accounting.

Deferred execution in `acpi_os_execute()` allocates a per-call work item and dispatches it to the appropriate workqueue based on ACPICA’s execution type. Hotplug uses a separate ordered workqueue to avoid deadlocks with driver removal paths that flush the normal ACPI workqueues.

Shutdown in `acpi_os_terminate()` removes the SCI handler, unmaps the pre-mapped generic addresses, and destroys the workqueues.

## Dependencies
The file depends on ACPICA, Linux workqueues, interrupt infrastructure, `ioremap`/RCU/list primitives, security lockdown APIs, raw PCI config access, and a wide slice of generic kernel services.

It also depends on `osi.c` for late `_OSI` initialization and on many architecture-specific helpers indirectly exposed through ACPI core headers.

## Integration Points
This file is the primary boundary layer between ACPICA and Linux. Almost every ACPI subsystem feature eventually passes through here for at least one service: memory access, scheduling, event dispatch, debug I/O, or synchronization.

Other ACPI drivers in this subset directly rely on its exports. `nvs.c` uses its iomem helpers, and the broader ACPI core depends on its SCI, `_OSI`, and sleep-preparation services.

## Risks
The permanent mapping cache is concurrency-heavy and mixes mutexes, RCU, and refcounts. Bugs there could lead to use-after-free, stale mappings, or leaked mappings.

The OSL also sits on critical paths for SCI handling and ACPICA work scheduling; mistakes here can destabilize the entire ACPI subsystem rather than a single driver.

Resource-enforcement policy is another risk area because “strict”, “lax”, and “no” materially change whether native drivers are blocked from touching ACPI OperationRegion resources.

## Test/Build Signals
This file is deeply exercised by any boot that enables ACPI, so regression signals tend to show up quickly as boot failures, missing SCI delivery, broken AML execution, or suspend/hotplug issues.

Build signals include successful linkage against ACPICA callbacks and the large number of exported symbols. Runtime signals include successful SCI registration, creation of the ACPI workqueues, correct `_OSI` initialization, and clean termination without leaked mappings or live interrupts.
