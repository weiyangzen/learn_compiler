# Research: sources/linux/drivers/hid/bpf/progs/XPPen__ACK05.bpf.c

## Purpose

This HID-BPF program fixes the XP-Pen ACK05 shortcut remote by disabling irrelevant interfaces, appending a usable vendor descriptor, switching the device into raw mode, and translating raw pad and battery vendor reports into Linux-visible reports.

## Important APIs/Data Structures

- `HID_BPF_ASYNC_MAX_CTX 1` enables one asynchronous HID-BPF context for output reports.
- `HID_BPF_CONFIG` binds UGEE VID `0x28bd`, ACK05 remote PID `0x0202`.
- Descriptor constants identify wired pad, dongle pad, stylus, and vendor descriptors.
- Report constants include standard pad report ID `6`, raw pad `0xf0`, raw battery `0xf2`, vendor report ID `2`, and report lengths.
- `fixed_rdesc_vendor` is appended to the existing vendor descriptor; `disabled_rdesc` replaces non-vendor descriptors.
- `switch_to_raw_mode()` sends a magic output report via `hid_bpf_hw_output_report()`.
- `last_button_state` is declared but not used in the visible event path.

## Control Flow

- `ack05_fix_rdesc()` appends `fixed_rdesc_vendor` after the original vendor descriptor, preserving output reports; all other known descriptors are renamed as disabled and replaced with `disabled_rdesc`.
- `probe()` accepts the four known descriptor sizes.
- For the vendor descriptor, `probe()` allocates a HID context, initializes async support, and immediately calls `switch_to_raw_mode()`.
- `ack05_fix_events()` processes only vendor report ID `2`.
- On reconnect reports, it schedules a delayed raw-mode switch.
- Raw pad reports move the raw report ID from byte `1` to byte `0`, convert wheel value `0x02` to `0xff`, and return length `8`.
- Raw battery reports similarly promote the raw battery report ID and return length `5`.

## Dependencies

- HID-BPF async helper infrastructure from `hid_bpf_async.h`.
- HID output report capability to send the raw-mode magic packet.
- Stable ACK05 vendor report protocol and reconnect signature.
- Local HID descriptor helper macros for the replacement vendor descriptor.

## Integration Points

- Coordinates descriptor fixup, hardware output reports, delayed async calls, and device-event translation.
- Preserves vendor output report support by appending rather than replacing the vendor descriptor.
- Presents raw pad and battery information through HID reports that Linux/userspace can parse.
- Disables unrelated exposed interfaces to avoid duplicate or misleading devices.

## Risks

- The raw-mode magic packet is device-protocol specific; firmware changes may require a different sequence.
- Async context limit `1` may constrain behavior if multiple devices are attached.
- Appending to the vendor descriptor assumes sufficient descriptor buffer space and compatible parsing of the original plus fixed sections.
- Reconnect detection is byte-specific and may miss alternate reconnect report forms.

## Test/Build Signals

- Build signal: BPF compilation must include async helper support and succeed with `HID_BPF_ASYNC_FUN` usage.
- Probe signal: descriptor sizes `102`, `177`, `109`, and `36` should be accepted, with raw-mode initialization only on the vendor descriptor.
- Runtime signal: after attach or reconnect, the remote should enter raw mode and emit `0xf0` pad reports plus `0xf2` battery reports.
- Regression signal: output reports needed for mode switching should still work because the vendor descriptor is appended, not overwritten.
