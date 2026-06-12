# Research: sources/linux/drivers/acpi/scan.c

## Purpose
Implements ACPI namespace enumeration, device object lifecycle management, hotplug handling, dependency deferral, default platform-device creation, and early/fixed-device registration. This is the core bridge from ACPICA namespace objects to Linux `struct acpi_device` and downstream device model objects.

## Important APIs/data structures
- Global coordination state:
  - `acpi_scan_lock`, `acpi_device_lock`, `acpi_dep_list_lock`, `acpi_hp_context_lock`
  - `acpi_dep_list`, `acpi_scan_handlers_list`, `acpi_bus_id_list`, `acpi_wakeup_device_list`, `acpi_scan_system_dev_list`
- Lifecycle helpers:
  - `acpi_init_device_object()`, `acpi_add_single_object()`, `acpi_device_add()`, `acpi_device_del()`, `acpi_scan_drop_device()`
- Enumeration entry points:
  - `acpi_bus_scan()`, `acpi_scan_init()`, `acpi_bus_register_early_device()`, `acpi_bus_trim()`
- Dependency and readiness APIs:
  - `acpi_scan_add_dep()`, `acpi_dev_clear_dependencies()`, `acpi_dev_ready_for_enumeration()`, `acpi_dev_get_next_consumer_dev()`
- Scan handler registration:
  - `acpi_scan_add_handler()`, `acpi_scan_add_handler_with_hotplug()`, `acpi_scan_match_handler()`, `acpi_scan_attach_handler()`
- Hotplug and reconfiguration:
  - `acpi_device_hotplug()`, `acpi_scan_hotplug_enabled()`, `acpi_reconfig_notifier_register()`
- Key structures:
  - `struct acpi_scan_handler`, `struct acpi_hotplug_profile`, `struct acpi_dep_data`, `struct acpi_scan_system_dev`

## Control flow
- Initialization:
  - `acpi_scan_init()` initializes subsystem-specific ACPI handlers, registers the generic scan handler, processes STAO/SPCR interaction for UART hiding, applies masked GPEs, scans the ACPI root, installs fixed button devices on non-reduced-hardware platforms, and marks scanning initialized.
- Namespace scan:
  - `acpi_bus_scan()` performs pass 1 to create `acpi_device` objects while deferring nodes with unmet `_DEP` requirements.
  - It then initializes CSI-2 software nodes, attaches handlers/drivers via `acpi_bus_attach()`, runs `acpi_scan_postponed()` for deferred branches, and cleans temporary CSI-2 state.
- Device creation:
  - `acpi_bus_check_add()` maps ACPI object types to bus device types, hides SPCR-described UARTs when STAO says so, checks dependencies on first pass, and calls `acpi_add_single_object()`.
  - `acpi_add_single_object()` allocates the device, initializes naming/IDs/status/power/wakeup state, ties it to the namespace, adds it to the Linux device model, and emits uevents.
- Driver/default enumeration:
  - `acpi_bus_attach()` evaluates current status and readiness, initializes power if needed, tries scan handlers, tries normal device binding, and falls back to `acpi_default_enumeration()` for platform/backlight/system-device behavior.
- Dependency clearing:
  - `_DEP` edges are stored in `acpi_dep_list`.
  - When a supplier becomes available, `acpi_dev_clear_dependencies()` decrements consumers’ unmet counts and queues deferred attach work asynchronously.
- Hotplug:
  - `acpi_device_hotplug()` serializes hotplug processing, routes notifications to dock logic, generic ACPI hotplug logic, or handler-specific callbacks, and reports completion through `_OST`.
  - Eject uses offline attempts, detach, `_LCK`, `_EJ0`, post-eject cleanup, and namespace/device deletion sequencing.
- Removal:
  - ACPICA delete notifications trigger `acpi_scan_drop_device()`, which invalidates the handle and queues ordered async device deletion work to avoid namespace-lock reentrancy.

## Dependencies
- ACPI core methods and walkers: `acpi_walk_namespace()`, `acpi_get_type()`, `acpi_attach_data()`, `acpi_get_data_full()`, `_STA`, `_DEP`, `_PRW`, `_CRS`, `_CCA`, `_EJD`, `_EJ0`, `_LCK`, `_OST`.
- Cross-file ACPI support from this directory:
  - `sleep.h` for wake/power-resource interaction.
  - `utils.c` helpers such as `acpi_has_method()`, `acpi_evaluate_integer()`, `acpi_evaluate_reference()`, `acpi_evaluate_ej0()`, `acpi_evaluate_lck()`, `acpi_evaluate_ost()`.
  - `sysfs.c` via `acpi_sysfs_add_hotplug_profile()`.
- Linux subsystems: platform bus, auxiliary bus, DMA/IOMMU setup, hotplug locking, async scheduling, sysfs/uevents, notifier chains, resource reservation.

## Integration points
- Acts as the central producer of `struct acpi_device` instances used by nearly all ACPI drivers.
- Provides exported hooks used by other ACPI components and drivers:
  - lock helpers
  - device lookup (`acpi_fetch_acpi_dev()`, `acpi_get_acpi_dev()`)
  - dependency APIs
  - bus scan/trim and early-device registration
  - reconfiguration notifier registration
- Integrates firmware details into Linux enumeration policy:
  - synthetic IDs for video/dock/bay/IBM SMBus cases
  - serial-bus child enumeration-by-parent
  - mother-board resource reservation after PCI claims BARs
  - SPCR/STAO UART suppression

## Risks
- High complexity and large surface area make ordering bugs likely, especially around hotplug, dependency deferral, and async deletion.
- Multiple locks interact with device hotplug and ACPICA namespace locking; incorrect call context can deadlock or race.
- Enumeration policy is heavily quirk-driven, with vendor- and topology-specific exceptions that may regress new firmware.
- Deferred dependency handling relies on accurate `_DEP` parsing and supplier signaling; missed clears can strand devices indefinitely.
- Device deletion is intentionally asynchronous; callers holding stale pointers without reference management are vulnerable.

## Test/build signals
- Build signals:
  - exports many GPL/public symbols and depends on broad ACPI configuration coverage.
  - `fs_initcall(acpi_reserve_motherboard_resources)` and `__init` paths show this file is exercised during early boot.
- Runtime signals:
  - logs namespace scan failures, resource reservation outcomes, hidden SPCR UART decisions, hotplug offline/eject failures, and object-add debug messages.
  - absence of `acpi_root` after root scan leaves ACPI device graph incomplete.
