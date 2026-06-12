# Research: sources/linux/include/uapi/linux/vbox_err.h

## Purpose
`vbox_err.h` defines VirtualBox status codes shared with the Linux VirtualBox guest UAPI. It provides stable integer values for success, general failures, memory/resource errors, file errors, network errors, and selected host-guest communication outcomes.

## Important APIs/Data Structures
There are no structs or enums; the API is a set of `#define` constants. `VINF_SUCCESS` is zero, most `VERR_*` values are negative, and `VINF_HGCM_ASYNC_EXECUTE` is a positive informational code. The constants cover categories such as invalid parameters, memory failures, permission/version/state problems, file/path errors, network/socket-style errors, and internal/device I/O errors.

## Control Flow
The header has no executable control flow. Runtime code returns or stores these values, especially in VirtualBox guest ioctl result fields, and callers branch according to success, informational, or error status.

## Dependencies
This header has no include dependencies. It is included by `vboxguest.h`, where the common ioctl header exposes a `rc` field documented as containing one of these values.

## Integration Points
The main integration point is VirtualBox Guest Additions userspace/kernel communication. `struct vbg_ioctl_hdr.rc` reports operation status using `VINF_*` or `VERR_*` values, making this header part of the ioctl ABI and host-guest error vocabulary.

## Risks
Risks include treating these values as Linux `errno` numbers. They are VirtualBox status codes and must not be blindly negated or remapped unless an interface explicitly does that conversion. Numeric stability matters because userspace may compare exact values.

## Test/Build Signals
Signals include compiling VirtualBox guest userspace with this header, ioctl tests that verify `rc` returns expected `VERR_*` codes for invalid input, and ABI checks that no status-code numeric values changed.
