# Research: sources/linux/drivers/hid/hid-emsff.c

## Purpose
This file adds memless rumble force-feedback support for the EMS Trio Linker Plus II HID adapter. It binds the EMS device, validates an output report, registers `FF_RUMBLE`, and translates Linux rumble effects into the adapter's report format.

## Important APIs/Data Structures
- `struct emsff_device` stores the output `hid_report` used for rumble commands.
- `emsff_play()` converts weak and strong rumble magnitudes from 16-bit Linux force-feedback values to 8-bit report bytes and submits the report.
- `emsff_init()` finds the first HID input device and first output report, validates that field zero has at least seven values, creates a memless force-feedback device, initializes report bytes, and sends an initial stop/zero report.
- `ems_probe()` parses and starts HID without generic force-feedback, then calls `emsff_init()`.

## Control Flow
`ems_probe()` runs for the EMS Trio Linker Plus II ID. It parses the HID descriptor, starts hardware with `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`, and initializes EMS-specific force feedback. On any initialization error after hardware start, it stops HID hardware and returns the error.

`emsff_init()` fails early if there is no input device, no output report, no report fields, or an undersized report field. After allocation, it advertises `FF_RUMBLE`, calls `input_ff_create_memless()` with `emsff_play()`, stores the output report, zeros the report payload with command byte `0x01`, submits it, and logs support.

When userspace plays a rumble effect, `emsff_play()` scales weak and strong magnitudes to bytes, writes weak to value index 1 and strong to index 2 of the first output field, and sends `HID_REQ_SET_REPORT`.

## Dependencies
- Linux HID core for report parsing, output report submission, hardware start/stop, and driver registration.
- Linux input force-feedback APIs for `FF_RUMBLE` and `input_ff_create_memless()`.
- `hid-ids.h` for EMS vendor and Trio Linker Plus II product IDs.

## Integration Points
- Registers HID driver `hkems` for `USB_VENDOR_ID_EMS` / `USB_DEVICE_ID_EMS_TRIO_LINKER_PLUS_II`.
- Integrates with evdev force feedback through a memless callback rather than exposing a hardware effect pool.
- Uses the existing HID output report discovered during parsing; no custom raw USB requests are used.

## Risks
- The implementation assumes the first input and first output report are the correct ones for rumble.
- Report byte indexes are hard-coded; adapter firmware or descriptor variants with a different output layout would misbehave.
- The allocated `emsff_device` is handed to the memless force-feedback layer; cleanup depends on input subsystem teardown rather than explicit driver removal code.
- If output reports exist but are shorter than expected, initialization fails the whole HID driver probe.

## Test/Build Signals
- Build requires HID output report APIs and input force-feedback support.
- Probe validation should check that `FF_RUMBLE` appears on the input device and that the initial zero report is accepted.
- Runtime validation should send weak-only, strong-only, combined, and zero rumble effects and inspect the output report bytes.
- Error-path validation should cover missing output reports, undersized output fields, and `input_ff_create_memless()` failure.
