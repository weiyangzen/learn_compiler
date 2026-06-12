# Research: sources/linux/drivers/hid/hid-alps.c

## Purpose
This driver supports ALPS HID touchpad and DualPoint devices that need vendor-specific register initialization and raw-report decoding. It handles U1 and T4-family devices, configures absolute touchpad mode, reports multitouch slots and button state, and optionally creates a second input device for an integrated pointing stick.

## Important APIs/Data Structures
- Product constants identify T3/T4, COSMO, U1, U1 PTP, U1 dual, and related ALPS devices.
- Register address and command constants define U1 and T4 feature-report protocols for reading configuration, enabling absolute modes, and setting feed formats.
- `enum dev_num` distinguishes `U1`, `T4`, and `UNKNOWN`.
- `struct alps_dev` stores the HID device, primary and secondary input devices, device type, maximum fingers, stick support, button counts, coordinate ranges, and physical dimensions.
- `struct t4_input_report` and `struct t4_contact_data` describe T4 raw input layout.
- Key helpers include `u1_read_write_register()`, `t4_read_write_register()`, `u1_init()`, `T4_init()`, `u1_raw_event()`, `t4_raw_event()`, and `alps_input_configured()`.

## Control Flow
`alps_probe()` allocates `struct alps_dev`, sets `HID_QUIRK_NO_INIT_REPORTS`, parses the descriptor, classifies the device by product ID, and starts HID hardware. `alps_input_mapping()` returns `-1`, suppressing default HID input mapping so the driver can configure input devices itself. When the HID input device is configured, `alps_input_configured()` opens the low-level HID device, starts I/O, runs either U1 or T4 initialization through feature-report register reads/writes, configures multitouch axes, pressure, buttons, and MT slots, and optionally registers a separate "DualPoint Stick" relative-pointer input device. At runtime, `alps_raw_event()` dispatches raw reports to the T4 or U1 decoder. Those decoders translate vendor packet layouts into multitouch slot state, coordinates, pressure, buttons, and pointing-stick relative movement.

## Dependencies
- Uses the Linux HID core for raw reports, feature reports, reset/resume callbacks, and device matching.
- Uses the input and multitouch APIs: `input_set_abs_params()`, `input_mt_init_slots()`, `input_mt_slot()`, `input_mt_report_slot_state()`, and `input_mt_sync_frame()`.
- Uses unaligned little-endian helpers for report parsing and register command construction.
- Depends on ALPS IDs from `hid-ids.h`.
- Uses power-management hooks through `pm_ptr(alps_post_resume)` and `pm_ptr(alps_post_reset)`.

## Integration Points
- Registered as the `hid-alps` HID driver for ALPS devices on any HID bus/group.
- Integrates with HID feature reports to configure vendor registers before normal input reporting.
- Integrates with the input subsystem as a multitouch touchpad and, when present, a separate pointing-stick device.
- Reset and resume hooks reapply absolute-report mode after device reset or system resume.
- The driver consumes raw reports and returns `1` when it has handled them, preventing default processing of vendor packet bytes.

## Risks
- Feature-report protocols are tightly coupled to U1 and T4 firmware layouts. Any device with a similar ID but changed report format could fail initialization or report incorrect coordinates.
- T4 register read validation uses casts from report buffers to `u32` and `u16`; this is compact but assumes accessible alignment and little-endian interpretation matching the device protocol.
- `t4_calc_check_sum()` rejects `offset + length >= 50`, so future larger report formats would need review before reuse.
- U1 raw parsing indexes contact data from `&data[i * 5]` while reading offsets up to `contact[7]`; correctness depends on the actual report layout and sufficient report length.
- The driver suppresses all default input mapping, so any missed control must be explicitly reported here.
- DualPoint secondary input registration failure aborts configuration after primary setup work, so error paths need hardware close and I/O stop to stay balanced.

## Test/Build Signals
- Build signal: the module should compile with HID, input, multitouch, and unaligned-access helpers available.
- Runtime signal: supported U1/T4 devices should initialize without feature-report errors such as failed register reads, checksum failures, or feed-config write failures.
- Runtime signal: the touchpad input device should expose multitouch X/Y axes, pressure, button bits, and correct buttonpad property when applicable.
- Runtime signal: DualPoint-capable U1 devices should expose a second relative-pointer device with stick buttons.
- Resume/reset signal: after suspend or reset, absolute touchpad reporting should continue because `alps_post_reset()` reapplies the required mode bits.
