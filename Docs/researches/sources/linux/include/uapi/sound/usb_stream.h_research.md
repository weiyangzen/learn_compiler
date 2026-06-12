# Research: sources/linux/include/uapi/sound/usb_stream.h

## Purpose
This UAPI header defines the shared memory layout and ioctl for the ALSA USB stream interface used by specialized userspace USB audio streaming clients.

## Important APIs/Data Structures
`USB_STREAM_INTERFACE_VERSION` identifies ABI version. `SNDRV_USB_STREAM_IOCTL_SET_PARAMS` configures stream parameters. `usb_stream_packet`, `usb_stream_config`, and `usb_stream` describe packet metadata, endpoint configuration, ring-buffer state, period sizes, and sync fields. `enum usb_stream_state` exposes stopped/syncing/ready/running/xrun states.

## Control Flow
Userspace configures parameters through ioctl, mmaps or otherwise shares the `usb_stream` state, monitors packet descriptors and state transitions, and coordinates period advancement with the driver.

## Dependencies
The file depends on ioctl macros and fixed-width C layout expectations; it has no explicit include in the header itself.

## Integration Points
It integrates with ALSA USB streaming driver support and low-latency/pro-audio userspace clients.

## Risks
Shared memory state can race if readers/writers do not follow expected synchronization. ABI version changes must be handled explicitly. Packet-array sizing is fixed by `packets[0]` flexible trailing usage.

## Test/Build Signals
Signals include successful parameter ioctl, expected stream state transitions, no XRUNs under valid workloads, and ABI version checks passing in userspace.
