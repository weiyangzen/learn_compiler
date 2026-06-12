# Research: sources/linux/drivers/hid/bpf/progs/Generic__touchpad.bpf.c

## Purpose
This HID-BPF syscall program queries Windows 8 multitouch touchpads for the HID Digitizers Pad Type feature and exports the result as a udev property.

## Important APIs/Data Structures
- `HID_BPF_CONFIG()` matches any bus/vendor/product in `HID_GROUP_MULTITOUCH_WIN_8`.
- `EXPORT_UDEV_PROP(HID_DIGITIZER_PAD_TYPE, 32)` declares the exported property.
- `HID_REPORT_DESCRIPTOR` is filled by `udev-hid-bpf`.
- `hw_req_buf[1024]` stores the feature report request/response.
- `probe()` scans report metadata and issues the hardware request.

## Control Flow
Probe iterates feature reports and fields looking for usage page `Digitizers` and usage `PadType`. If found, it allocates a HID-BPF context for the target HID ID, sends a `HID_REQ_GET_REPORT` feature request using the report ID, releases the context, extracts the pad type bits, and writes a string property: Clickpad, Pressurepad, Discrete, or Unknown.

## Dependencies
It depends on HID-BPF syscall kfuncs, generated report-descriptor metadata helpers, HID usage constants, and a userspace loader that provides `HID_REPORT_DESCRIPTOR` and receives exported udev properties.

## Integration Points
Unlike event-fixup programs, this is a probe-time information program. Its output integrates with udev through `EXPORT_UDEV_PROP`/`UDEV_PROP_SPRINTF`.

## Risks
The program performs a synchronous hardware feature request during probe. Devices that reject the request return an error property flow. Descriptor metadata must correctly represent bit offsets for `EXTRACT_BITS()`.

## Test/Build Signals
Signals include BPF verifier acceptance, probe failure on devices without PadType, successful feature report retrieval, and the expected `HID_DIGITIZER_PAD_TYPE` udev property value.
