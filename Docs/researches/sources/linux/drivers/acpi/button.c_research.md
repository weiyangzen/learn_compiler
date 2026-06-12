# Research: sources/linux/drivers/acpi/button.c

## Purpose
Implements ACPI power-button, sleep-button, and lid-switch support by translating ACPI fixed events or notify events into Linux input events, exposing legacy lid state through `/proc/acpi`, and handling firmware-specific lid quirks.

## Important APIs/Data Structures
- `struct acpi_button`: per-device state containing the ACPI device, input device, type, lid timing/history, suspend state, and initialization status.
- `button_device_ids[]`: binds lid, sleep, and power ACPI HIDs.
- Lid helpers: `acpi_lid_evaluate_state()`, `acpi_lid_notify_state()`, `acpi_lid_update_state()`, `acpi_lid_initialize_state()`, and exported `acpi_lid_open()`.
- Event handlers: `acpi_lid_notify()`, `acpi_button_notify()`, `acpi_button_event()` for fixed power/sleep button events.
- Filesystem glue: `acpi_button_add_fs()` and `acpi_button_remove_fs()` create/remove `/proc/acpi/button/lid/.../state`.
- Driver lifecycle: `acpi_button_probe()`, `acpi_button_remove()`, suspend/resume callbacks, and module parameter handlers for `lid_init_state`.

## Control Flow
Module init picks a lid initialization policy, either from the module parameter or DMI quirk table, and registers the `acpi-button` platform driver unless ACPI is disabled. Probe identifies the HID, assigns button type, allocates an input device, optionally installs the lid input `open` callback, and creates the legacy procfs state file for lids.

After input registration, the driver enables wakeup and installs the right ACPI event source. Power and sleep buttons may use ACPI fixed-event handlers if firmware marks them as fixed buttons; otherwise the driver installs ACPI notify handlers. Lid devices always use `acpi_lid_notify()`.

Lid handling is the most complex path. The input open callback captures initial `_LID` state and invokes `acpi_lid_initialize_state()` according to `lid_init_state`. Later status notifications call `acpi_lid_update_state()`, which reevaluates `_LID`, may trigger `acpi_pm_wakeup_event()`, and feeds `acpi_lid_notify_state()`. That function rate-limits repeated identical states, works around firmware that never reports opens or reports unreliable initial closed states, and may inject a complement switch event so userspace can still observe reliable close events.

Power/sleep button notifications call `acpi_button_notify()`, wake the system, suppress duplicate key injection during suspend or wake-only notifications, emit `KEY_POWER` or `KEY_SLEEP`, and generate an ACPI netlink event with a push count.

## Dependencies
- ACPI core for fixed events, device notify handlers, wakeup events, and device metadata.
- Input subsystem for `EV_KEY`/`EV_SW`, lid switch reporting, and wake key generation.
- Procfs/seq_file for the legacy lid state interface under `/proc/acpi`.
- DMI matching for platform lid quirks.
- Platform-driver infrastructure and PM sleep callbacks.

## Integration Points
- Registers as the `acpi-button` platform driver for standard button/lid ACPI HIDs.
- Exports `acpi_lid_open()` so GPU and graphics drivers can query lid state.
- Emits Linux input events consumed by userspace power management stacks.
- Uses ACPI wakeup integration so button/lid activity can wake suspended systems.
- Generates ACPI netlink events for button presses in parallel with input events.

## Risks
- Lid behavior is firmware-fragile, and the driver contains several policy modes plus DMI quirks to compensate; changing initialization or repeat-event logic can easily regress laptops/tablets with broken `_LID`.
- The driver assumes effectively a single lid device via the global `lid_device`, so multi-lid systems are not handled robustly.
- Procfs support is legacy and singular; a second lid device is explicitly rejected.
- Fixed-event versus notify-handler selection depends on ACPI device type metadata; mismatches could lose events or create duplicate delivery.

## Test/Build Signals
- Built as a loadable ACPI module with `module_init(acpi_button_init)`.
- Runtime success is visible through input devices for power/sleep/lid and, for lids, `/proc/acpi/button/lid/<BID>/state`.
- Boot/runtime logs show unsupported HIDs, duplicate lid devices, and one-time warnings for non-compliant lid behavior.
- Suspend/resume tests should verify wake key delivery, lid state reinitialization, and that repeated lid transitions still reach userspace on quirked firmware.
