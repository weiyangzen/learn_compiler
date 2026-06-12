# Research: sources/linux/include/uapi/linux/vboxguest.h

## Purpose
`vboxguest.h` defines the Linux VirtualBox Guest Additions ioctl ABI for `/dev/vboxguest`-style communication. It wraps VMMDev requests, HGCM service calls, event waiting, capability management, balloon checking, logging, and coredump requests in stable ioctl structures.

## Important APIs/Data Structures
`struct vbg_ioctl_hdr` is the common ioctl header with input size, version, request type, VirtualBox return code, output size, and reserved fields. `VBG_IOCTL_HDR_VERSION` and `VBG_IOC_VERSION` gate compatibility. Specific payloads include `vbg_ioctl_driver_version_info`, `vbg_ioctl_hgcm_connect`, `vbg_ioctl_hgcm_disconnect`, `vbg_ioctl_hgcm_call`, `vbg_ioctl_log`, `vbg_ioctl_wait_for_events`, `vbg_ioctl_change_filter`, `vbg_ioctl_acquire_guest_caps`, `vbg_ioctl_set_guest_caps`, `vbg_ioctl_check_balloon`, and `vbg_ioctl_write_coredump`. Ioctl macros include `VBG_IOCTL_DRIVER_VERSION_INFO`, `VBG_IOCTL_VMMDEV_REQUEST(s)`, `VBG_IOCTL_VMMDEV_REQUEST_BIG`, `VBG_IOCTL_HGCM_CONNECT`, `DISCONNECT`, `CALL_32`, `CALL_64`, `CALL(s)`, `LOG(s)`, `WAIT_FOR_EVENTS`, `INTERRUPT_ALL_WAIT_FOR_EVENTS`, `CHANGE_FILTER_MASK`, `ACQUIRE_GUEST_CAPABILITIES`, `CHANGE_GUEST_CAPABILITIES`, `CHECK_BALLOON`, and `WRITE_CORE_DUMP`.

## Control Flow
Typical userspace flow begins with `VBG_IOCTL_DRIVER_VERSION_INFO` to negotiate the session interface. VMMDev requests are then submitted through small or big request ioctls. HGCM clients connect to a service, issue calls with trailing parameter arrays, and disconnect. Event consumers wait with a timeout and event mask, can interrupt waits for the session, and manage filter or guest capability masks. Ballooning flow checks whether memory handling is completed in kernel mode or must be handled by userspace.

## Dependencies
The header includes `<asm/bitsperlong.h>`, `<linux/ioctl.h>`, `<linux/vbox_err.h>`, and `<linux/vbox_vmmdev_types.h>`. It depends on VirtualBox status codes for `hdr.rc` and on VMMDev/HGCM structures for service locations and call parameters.

## Integration Points
The integration point is the VirtualBox guest kernel driver and userspace Guest Additions tools. It also links to host-guest communication services through HGCM and to VMMDev request handling through the generic request ioctls.

## Risks
Risk is concentrated in ABI framing. Every ioctl payload begins with `vbg_ioctl_hdr`, many structures use in/out unions, and `size_in`/`size_out` control copying. HGCM calls have architecture-specific 32/64-bit ioctl variants and a trailing parameter array whose count must match the buffer size. Reserved fields are marked MBZ and should be zeroed by userspace.

## Test/Build Signals
Signals include compiling userspace against the header, checking `VMMDEV_ASSERT_SIZE` size assertions, exercising version negotiation, invalid-input paths that produce `VERR_*` in `hdr.rc`, HGCM connect/call/disconnect smoke tests, event wait/interrupt tests, and 32-bit compatibility tests for HGCM call payloads.
