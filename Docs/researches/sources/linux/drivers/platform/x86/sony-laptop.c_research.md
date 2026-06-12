# Research: sources/linux/drivers/platform/x86/sony-laptop.c

## Purpose

`sony-laptop.c` supports Sony VAIO laptop extras through two ACPI device families: modern SNC (`SNY5001`) and older SPIC (`SNY6001`). It exposes hotkeys and jogdial input, platform sysfs controls, backlight, rfkill devices, thermal and battery-related controls, and optional legacy `sonypi` compatibility. The module can register both the SNC and SPIC platform drivers depending on DMI and module parameters.

## Important APIs/Data Structures

- `struct sony_laptop_input_s` owns shared input state for Sony keys and jogdial, including two input devices, a FIFO, a release-key timer, and a user count shared by SNC and SPIC paths.
- `sony_laptop_input_index` and `sony_laptop_input_keycode_map` translate `SONYPI_EVENT_*` values into Linux input keycodes.
- `sony_pf_add`/`sony_pf_remove` manage a shared platform device named `sony-laptop` used for sysfs files from both SNC and SPIC support.
- `struct sony_nc_value` describes generic SNC sysfs attributes, possible ACPI getter/setter method names, validation callbacks, cached values, and debug-only state.
- `sony_nc_handles` caches SNC capability handles read via `SN00`; `sony_call_snc_handle` translates a handle and command into an `SN07` call.
- SNC feature control structures include keyboard backlight, battery care, thermal profile, lid resume, graphics switch, touchpad, and dynamically allocated device attributes for USB charge, high-speed charging, fan, low battery, panel ID, and smart connect.
- `sony_rfkill_devices` and `sony_rfkill_handle` expose WLAN, Bluetooth, WWAN, and WiMAX rfkill devices when SNC radio enumeration reports them.
- `struct sony_pic_dev` stores SPIC ACPI resource, IRQ, I/O port, model type, event tables, mutex, and power-state fields.
- `sonypi_compat_s` implements optional legacy misc-device FIFO behavior when `CONFIG_SONYPI_COMPAT` is enabled.

## Control Flow

Module init optionally registers the SPIC driver when `no_spic` is false and DMI identifies a Sony VAIO, then always registers the SNC driver. SNC probe sets ACPI class, checks device presence, creates the shared platform device, optionally walks ACPI methods in debug mode, sets up shared input devices, enables `ECON` when present, caches SNC handles through `SN00`, runs handle-specific setup, registers vendor backlight if selected by ACPI backlight policy, creates generic SNC sysfs attributes by probing method availability, and installs an ACPI notify handler.

SNC notifications either decode new-style events `>= 0x90` by mapping the event offset into cached handles or pass old-style events directly to input. Known SNC handles drive hotkeys, rfkill updates, and graphics-switch status. After handling a new-style event, the driver clears it with `SN05` and emits an ACPI netlink event. SNC remove reverses notify, backlight, sysfs, feature-specific controls, handle cache, shared platform device, and input setup. SNC resume restores cached generic sysfs-set values, reruns `ECON`, resumes thermal/rfkill/hotkey setup, and re-enables SNC events.

SPIC probe detects model type from Intel PCI IDs, parses possible ACPI resources with `_PRS`, creates shared input devices and optional `sonypi` compatibility, requests I/O regions and IRQs, enables the device with `_SRS` and low-level port initialization, creates the shared platform device, and adds SPIC sysfs attributes. The SPIC IRQ handler reads event and data-mask bytes from I/O ports, decodes them through model-specific event tables and masks, reports input events, and mirrors events to the legacy compatibility FIFO. SPIC remove disables ACPI resources, frees IRQs/I/O regions, removes compatibility and sysfs state, removes input and platform state, and frees parsed resources.

## Dependencies

The driver depends on ACPI platform matching, ACPI method/resource evaluation, DMI matching, PCI ID probing for SPIC model detection, raw I/O port access, IRQ handling, EC reads/writes, input, backlight, rfkill, platform devices, sysfs, kfifo, timers, mutexes, optional misc devices, and ACPI video backlight policy.

## Integration Points

- ACPI match tables bind SNC to `SNY5001` and SPIC to `SNY6001`.
- Input integration exposes `Sony Vaio Keys` and `Sony Vaio Jogdial`.
- Shared platform device `sony-laptop` hosts sysfs attributes for SNC generic methods, SNC handle features, and SPIC controls.
- Backlight registers a vendor backlight named `sony` through legacy `GBRT`/`SBRT` or newer SNC handle protocols.
- Rfkill integration exposes Sony WLAN, Bluetooth, WWAN, and WiMAX devices according to SNC radio enumeration.
- ACPI netlink events are generated for SNC notifications with event type categories for hotkey, killswitch, and graphics switch.
- Optional `sonypi` misc compatibility exposes legacy read/poll/ioctl behavior and event FIFO delivery.

## Risks

- The file combines two substantially different hardware paths with shared global input and platform-device reference counts; cross-path lifetime bugs would be hard to reproduce.
- Many SNC controls allocate one-off global control objects and sysfs attributes; duplicate handles or partial setup failures can leave feature state absent or busy.
- SNC command values are handle-specific bit encodings, so small command mistakes can affect unrelated firmware settings.
- SPIC uses raw I/O ports, IRQs, ACPI resource rewriting, and model-specific event tables; hardware variance is high.
- Several helpers return generic `-EIO`, `-EINVAL`, or `-1`, which limits diagnostic precision.
- The shared input release timer and FIFO synthesize key releases; missed cleanup could leave keys logically pressed, so `sony_laptop_remove_input` drains and releases pending keys.
- Optional legacy compatibility touches EC addresses and backlight methods directly, increasing coupling between modern and old interfaces.

## Test/Build Signals

Build coverage requires ACPI, platform device, input, backlight, rfkill, DMI, PCI, raw port I/O, IRQ, EC access, timers, kfifo, sysfs, and optionally `CONFIG_SONYPI_COMPAT`. Runtime signals include SNC binding to `SNY5001`, SPIC binding to `SNY6001` on VAIO DMI systems, creation of `Sony Vaio Keys` and `Sony Vaio Jogdial`, `sony-laptop` platform sysfs files, vendor backlight registration when policy selects it, rfkill devices when radio enumeration succeeds, SPIC IRQ event decoding, ACPI notify decoding for SNC events, and clean suspend/resume restoring SNC values and re-enabling SPIC/SNC event delivery.
