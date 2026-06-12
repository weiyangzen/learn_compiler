# Research: sources/linux/drivers/acpi/bus.c

## Purpose
Provides the core ACPI bus implementation: early subsystem bring-up, ACPI namespace activation, driver/device matching, notification routing, `_OSC` negotiation, uevent support, and bus registration for ACPI-enumerated devices.

## Important APIs/Data Structures
- Global roots: `acpi_root`, `acpi_root_dir`, `acpi_kobj`.
- Status/data helpers: `acpi_bus_get_status_handle()`, `acpi_bus_get_status()`, `acpi_bus_attach_private_data()`, `acpi_bus_get_private_data()`, `acpi_bus_detach_private_data()`.
- `_OSC` machinery: `acpi_eval_osc()`, `acpi_run_osc()`, `acpi_osc_handshake()`, plus global capability results such as `osc_sb_apei_support_acked`, `osc_pc_lpi_support_confirmed`, `osc_cpc_flexible_adr_space_confirmed`, and `osc_sb_native_usb4_control`.
- Notify plumbing: `acpi_bus_notify()`, `acpi_dev_install_notify_handler()`, `acpi_dev_remove_notify_handler()`, `acpi_sb_notify()`.
- Matching APIs: `acpi_match_acpi_device()`, `acpi_match_device()`, `acpi_driver_match_device()`, `acpi_device_get_match_data()`, `acpi_set_modalias()`, `acpi_companion_match()`.
- Bus/driver lifecycle: `__acpi_bus_register_driver()`, `acpi_bus_unregister_driver()`, `acpi_device_probe()`, `acpi_device_remove()`, and exported `acpi_bus_type`.
- Init path: `acpi_early_init()`, `acpi_subsystem_init()`, `acpi_bus_init()`, `acpi_init()`.

## Control Flow
Initialization is split into stages. `acpi_early_init()` reallocates root tables and initializes ACPICA before EFI virtual mode changes. `acpi_subsystem_init()` switches the platform into ACPI mode. Later `acpi_init()` creates `/sys/firmware/acpi`, initializes PCC support, runs `acpi_bus_init()`, then sequences follow-on subsystems such as FFH, scan, EC, debugfs, wakeup, debugger, and VIOT.

`acpi_bus_init()` loads ACPI tables, probes ECDT-backed EC state before AML-heavy object init, enables the interpreter, fully initializes namespace objects, negotiates platform and USB4 `_OSC` control, installs a table handler, initializes sysfs/sleep/IRQ routing, installs the root system-notify handler, creates `/proc/acpi`, and registers `acpi_bus_type`.

Device matching and binding flow through the bus callbacks. `acpi_bus_match()` checks `match_driver` and ACPI IDs. `acpi_device_probe()` calls the ACPI driver’s `add` op, optionally installs a per-device notify handler, and takes a device reference. `acpi_device_remove()` reverses that, removing notify handlers first and then calling the driver’s `remove` op.

Notification handling has two levels. `acpi_bus_notify()` handles global system notifications, mainly hotplug-related events, resolves the target `acpi_device`, and schedules ACPI hotplug or reports failure with `_OST`. Per-device notification helpers install/remove driver or custom handlers, and `acpi_sb_notify()` separately handles `\_SB` graceful-shutdown requests via a work item that repeatedly reports shutdown progress.

## Dependencies
- ACPICA core for table loading, namespace initialization, method evaluation, `_OSC`, `_PIC`, and notify registration.
- Internal ACPI subsystems referenced through `internal.h`: scan, sysfs, EC, sleep, wakeup, debugger, FFH, PCC, processor control, and table notifications.
- Linux driver core for bus registration, driver binding, uevents, kobjects, and device iteration.
- DMI on x86 for DSDT copy quirks.
- Architecture/platform helpers such as PCI MMCFG, GHES/HEST, PRMT, VIOT, and regulator constraints.

## Integration Points
- Defines and exports the `acpi` bus that other ACPI drivers register against.
- Supplies common exported helpers used throughout the tree for status checks, matching, modalias setup, child iteration, and notify-handler registration.
- Negotiates firmware/OS ownership for platform features including APEI, low-power idle, CPPC register flexibility, and USB4 tunneling.
- Creates both sysfs (`/sys/firmware/acpi`) and procfs (`/proc/acpi`) anchors consumed by the rest of the ACPI stack.
- Connects ACPI hotplug events to the namespace scanner and `_OST` status reporting.

## Risks
- This file sits on the critical boot path; failures in table loading, ACPICA init, `_OSC`, or IRQ model setup can disable ACPI globally.
- Matching logic must balance ACPI IDs, shared companions, and DT-compatible fallbacks; errors here can cause duplicate binding or missed devices.
- `_OSC` negotiation changes global feature flags consumed by other drivers; silent capability masking can disable advanced features without a hard failure.
- Notify handling is concurrency-sensitive because hotplug, async AML, and device lifetime all interact; incorrect reference handling would be high impact.
- The graceful-shutdown worker loops indefinitely by design once started, assuming the system will power off before the loop matters.

## Test/Build Signals
- Built into ACPI core and entered through `subsys_initcall(acpi_init)`.
- Boot logs show key milestones: ACPI core revision, interpreter enabled, interrupt routing model, `_OSC` support/control masks, and hotplug/firmware errors.
- Functional signals include populated ACPI sysfs/proc trees, successful ACPI driver binding, correct modalias generation, and working ACPI hotplug.
- Regressions often surface early as missing ACPI devices, failed `_PIC`/`_OSC`, disabled subsystems, or broken wake/shutdown notifications.
