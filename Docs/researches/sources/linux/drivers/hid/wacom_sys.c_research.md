# Research: sources/linux/drivers/hid/wacom_sys.c

## Purpose
`wacom_sys.c` is the system integration layer for the Wacom HID driver. It owns HID driver registration, probe/remove/resume, HID report-mode setup, input-device allocation/registration, shared state between sibling pen/touch interfaces, LED/sysfs/power-supply/remote support, wireless tablet reconfiguration, and raw-event handoff to the Wacom packet parser.

## Important APIs/data structures
- HID driver callbacks are `wacom_probe`, `wacom_remove`, `wacom_resume`, `wacom_reset_resume`, and `wacom_raw_event`, registered in `wacom_driver`.
- `wacom_get_report` and `wacom_set_report` wrap `hid_hw_raw_request` with retry handling for feature/output report traffic.
- Pen serial ordering uses `wacom_wac_queue_insert`, `wacom_wac_queue_flush`, and `wacom_wac_pen_serial_enforce` with a devres-managed `kfifo_rec_ptr_2`.
- HID parsing helpers include `wacom_feature_mapping`, `wacom_usage_mapping`, `wacom_parse_hid`, `wacom_post_parse_hid`, and `wacom_retrieve_hid_descriptor`.
- Shared interface state is represented by local `struct wacom_hdev_data`, a global `wacom_udev_list`, and a `struct wacom_shared` embedded in each shared-data object.
- LED support includes sysfs attribute groups, LED class registration helpers, `wacom_led_control`, `wacom_led_putimage`, `wacom_initialize_leds`, `wacom_led_find`, and `wacom_led_next`.
- Battery support uses `struct wacom_battery`, `wacom_battery_get_property`, `__wacom_initialize_battery`, `wacom_initialize_battery`, `wacom_destroy_battery`, and `wacom_battery_work`.
- Remote support uses `wacom_initialize_remotes`, `wacom_remote_work`, per-remote input creation, sysfs serial directories, unpair commands, and per-remote batteries.
- Core input/resource flow is handled by `wacom_allocate_inputs`, `wacom_setup_inputs`, `wacom_register_inputs`, `wacom_parse_and_register`, and `wacom_release_resources`.

## Control flow
- Probe validates table data, sets HID quirks, allocates `struct wacom`, initializes work/timer/mutex state, parses the HID descriptor, optionally starts bootloader devices in hidraw-only mode, then calls `wacom_parse_and_register`.
- `wacom_parse_and_register` computes packet length, opens a devres group, allocates the pen serial FIFO and three input devices, handles Bamboo Pad special cases, sets default physical dimensions, parses HID feature/input reports, applies Wacom quirks, validates device type, computes resolution, updates input names, adds shared sibling data, sets input capabilities, starts HID hardware, registers input devices, initializes pad LEDs/remotes, schedules mode query, handles special Bamboo touch/pen exclusions, opens wireless-monitor interfaces, stores shared values, and closes the devres group.
- Raw input reports enter `wacom_raw_event`. Bootloader devices ignore parser handoff; other devices may queue reports until tool serial data is present, then set `wacom_wac.data` and call `wacom_wac_irq`.
- Mode/report setup uses `_wacom_query_tablet_data`, `wacom_set_device_mode`, `wacom_hid_set_device_mode`, and Bluetooth-specific `wacom_bt_query_tablet_data` to switch tablets from mouse-like/default modes to richer Wacom data modes.
- Wireless work tears down existing stylus/touch resources, detects connected PID from the monitor interface, looks up matching Wacom feature data, and re-runs parse/register on sibling interfaces.
- Mode-change work tears down shared pen/touch siblings, stops HID hardware, updates direct/indirect mode flags, and re-runs parse/register for both sides.
- Remove stops HID hardware, cancels all delayed/workqueue jobs, deletes the idle timer, removes Bluetooth sysfs, disables LED groups, and releases devres-managed resources for non-remote devices.

## Dependencies
- Depends on `wacom.h` and `wacom_wac.h` for core state, feature tables, constants, packet parser hooks, capability setup, and report callbacks.
- Uses HID core APIs for parsing, hardware start/stop/open/close, raw report requests, report traversal, raw event replay, descriptor path comparison, and hidraw/HID driver connection masks.
- Uses Linux input APIs including multitouch slot initialization, device allocation/registration, input ids, and open/close callbacks.
- Integrates with sysfs/kobject/devres, LED class/triggers, power_supply, USB interface/device helpers, kfifo, workqueues, timers, mutexes, spinlocks, and Bluetooth/USB bus distinctions.

## Integration points
- `module_hid_driver(wacom_driver)` binds devices from `wacom_ids`.
- Packet parsing and event interpretation are delegated to Wacom core helpers: `wacom_wac_irq`, `wacom_wac_report`, `wacom_wac_event`, `wacom_wac_usage_mapping`, and capability setup functions.
- Shared data links sibling pen/touch HID devices so touch mute switches, direct/indirect mode, and input references can coordinate across interfaces.
- LED class devices and Wacom-specific sysfs attributes expose status LED selection, luminance, button OLED images, Bluetooth speed, remote modes, and unpair controls.
- Power-supply devices expose tablet and remote battery status to the kernel power framework.

## Risks
- The probe/register path is large and stateful. Failures after partial HID start, input registration, LED registration, remote creation, or shared-data insertion must release the correct devres group and stop hardware in the right order.
- Sibling detection relies on VID/PID, physical path comparison, and generic-device heuristics. Incorrect matching can share state between unrelated interfaces or fail to coordinate true siblings.
- Raw event queuing for tool serial enforcement can drop events when the FIFO fills and replays reports through `hid_report_raw_event`; parser assumptions must tolerate delayed ordering.
- LED and remote paths combine sysfs, input devices, devres groups, kobjects, and asynchronous work. Lifetime mistakes can leak devices or access freed LED groups during disconnect.
- Wireless and mode-change work intentionally tears down and rebuilds resources while HID devices exist; concurrent input opens, raw events, or pending work need the existing cancellation and locking discipline.
- `wacom_set_device_mode` retries until a report byte comparison succeeds, but firmware behavior varies; failures are often treated as non-fatal, so devices may run with reduced capability.

## Test/build signals
- Build coverage requires Wacom feature tables, packet parser code, HID, input, LED, power_supply, USB, Bluetooth-relevant paths, sysfs, and kfifo support.
- Probe tests should cover generic HID Wacom devices, legacy table-driven devices, bootloader hidraw-only devices, Bluetooth devices with the `speed` attribute, wireless receiver monitor/stylus/touch interfaces, Bamboo Pad special cases, and remote devices.
- Runtime tests should verify pen/touch/pad input registration, raw report parsing, HID mode switching after delayed init and resume, LED class/sysfs behavior, button image upload sizes, battery registration/destruction, remote pairing/unpairing, and mode-change rebuilds.
- Teardown tests should unplug during active input, LED sysfs writes, delayed init, wireless work, remote work, and AES battery cleanup to validate work cancellation and devres release ordering.
