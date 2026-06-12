# Research: sources/linux/sound/virtio/virtio_kctl.c

## Purpose
This file implements VirtIO sound mixer/control elements. It parses device control metadata, creates ALSA controls, handles get/put/TLV operations via control virtqueue messages, and dispatches control notifications.

## Important APIs/Data Structures
Mapping tables convert VirtIO control types, access flags, and event masks to ALSA equivalents. Public APIs are `virtsnd_kctl_parse_cfg()`, `virtsnd_kctl_build_devs()`, and `virtsnd_kctl_event()`. `struct virtio_kctl` stores each ALSA control and optional enumerated items.

## Control Flow
Parsing reads the control count, allocates info/control arrays, queries `VIRTIO_SND_R_CTL_INFO`, and fetches enum item strings for enumerated controls. Build creates one `snd_kcontrol` per VirtIO control, maps access flags, attaches TLV callback when needed, and adds it to the card. Info callbacks expose type/range/count/items. Get and put send `CTL_READ` and `CTL_WRITE` messages, translating values by type and endian. TLV operations allocate a temporary buffer, copy to/from userspace, and send TLV read/write/command requests. Event handling maps VirtIO masks to ALSA masks and calls `snd_ctl_notify()`.

## Dependencies
It depends on ALSA control APIs, userspace copy helpers, virtio config, control-message APIs, and VirtIO sound UAPI control structures.

## Integration Points
`virtio_card.c` parses/builds controls only when `VIRTIO_SND_F_CTLS` is negotiated and dispatches `VIRTIO_SND_EVT_CTL_NOTIFY` events here.

## Risks
Mapping tables assume device type/access/mask values are within array bounds; malformed values could index out of range. Get takes an extra message reference to inspect the response after synchronous send. TLV buffer sizes are caller-provided and need careful userspace copy handling.

## Test/Build Signals
Runtime tests should cover every supported control type, enum item names, read/write permissions, TLV read/write/command, notification masks, invalid control IDs, device errors, and feature-off operation without controls.
