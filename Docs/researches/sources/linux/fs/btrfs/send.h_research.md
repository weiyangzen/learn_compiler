# Research: sources/linux/fs/btrfs/send.h

## Purpose
This header defines the Btrfs send stream wire-format constants and declares the kernel entry point used to generate send streams. It is the shared contract between the send implementation and any code that needs command, attribute, header, buffer-size, or protocol-version definitions.

## Important APIs/Data Structures
- `BTRFS_SEND_STREAM_MAGIC` is the stream magic string written at the beginning of a send stream unless the caller requests omission.
- `BTRFS_SEND_STREAM_VERSION` selects the highest supported stream version at build time: version 3 with `CONFIG_BTRFS_EXPERIMENTAL`, otherwise version 2.
- `BTRFS_SEND_BUF_SIZE_V1` is the legacy 64 KiB command buffer size. `BTRFS_SEND_BUF_SIZE_V2` is sized for a header plus maximum compressed extent payload and aligned to `PAGE_SIZE`.
- `enum btrfs_tlv_type` names generic TLV payload kinds such as integers, binary data, strings, UUIDs, and Btrfs timespecs.
- `struct btrfs_stream_header` contains the stream magic and little-endian protocol version.
- `struct btrfs_cmd_header` contains per-command payload length, command ID, and CRC32C field. The CRC covers the command header and payload with the CRC field zeroed before calculation.
- `struct btrfs_tlv_header` contains a little-endian attribute type and length. The header notes that protocol v2 treats `BTRFS_SEND_A_DATA` specially.
- `enum btrfs_send_cmd` enumerates all stream commands by protocol version, including subvolume/snapshot creation, inode creation, namespace changes, xattrs, writes, clones, metadata updates, fallocate, file attributes, encoded writes, fs-verity enablement, and max-command sentinels.
- The anonymous attribute enum enumerates all command attributes, including UUIDs, ctransids, inode metadata, paths, file offsets, write data, clone metadata, fallocate mode, file flags, encoded-write metadata, compression/encryption, and verity descriptor fields.
- `long btrfs_ioctl_send(struct btrfs_root *send_root, const struct btrfs_ioctl_send_args *arg)` is the ioctl helper implemented in `send.c`.

## Control Flow
This header does not implement executable control flow. It shapes control flow in `send.c` by defining version ceilings (`BTRFS_SEND_C_MAX_V1`, `BTRFS_SEND_C_MAX_V2`, `BTRFS_SEND_C_MAX_V3` and matching attribute maxima), buffer sizing, and the packed structures written into the output stream. `send.c` chooses a protocol version, emits `btrfs_stream_header`, starts each command with `btrfs_cmd_header`, appends `btrfs_tlv_header` attributes, and gates newer commands against the max values defined here.

## Dependencies
The header depends on Linux integer types, size constants, and alignment helpers. It forward-declares `struct btrfs_root` and `struct btrfs_ioctl_send_args` so callers can include the send interface without pulling in the full Btrfs root and ioctl definitions. It also depends on Btrfs compression sizing through `BTRFS_MAX_COMPRESSED`, which is used by the v2 buffer-size macro.

## Integration Points
- `send.c` includes this header for all stream command and attribute IDs, stream header layouts, buffer sizes, and the `btrfs_ioctl_send()` declaration.
- The ioctl argument path supplies `struct btrfs_ioctl_send_args`, whose flags and version select which protocol constants from this header are valid.
- Receive-side stream parsing must understand the same packed header layouts, command IDs, attribute IDs, little-endian fields, and protocol-version boundaries.
- Build configuration affects the exposed maximum protocol version through `CONFIG_BTRFS_EXPERIMENTAL`, making fs-verity send-stream support conditional.

## Risks
- Wire-format changes are compatibility-sensitive. Reordering or renumbering command or attribute values would break existing send/receive streams.
- The packed header structs use fixed little-endian fields; removing packing or changing field sizes would alter the on-wire format.
- Protocol v2 changes `BTRFS_SEND_A_DATA` so the data attribute has only a type field and implicit remaining-command length. Any implementation using this enum must honor that special case.
- `BTRFS_SEND_STREAM_VERSION` can expose version 3 only under an experimental config, so callers must not assume verity commands are always available.
- `BTRFS_SEND_BUF_SIZE_V2` depends on compressed extent sizing and page alignment; undersizing it would make encoded writes overflow the command buffer, while oversized allocations increase per-send memory pressure.

## Test/Build Signals
- Build signals include successful inclusion by `send.c`, correct visibility of `BTRFS_MAX_COMPRESSED`, and no prototype mismatch for `btrfs_ioctl_send()`.
- Stream-format tests should validate exact header sizes, packed layout, little-endian encoding, CRC coverage expectations, and command payload length semantics.
- Compatibility tests should verify version 1 rejects v2/v3 commands and uses the 64 KiB buffer model, version 2 accepts fallocate/fileattr/encoded-write semantics, and version 3 exposes verity attributes only when the build configuration enables it.
- Receiver interoperability is the main runtime signal: streams using these command and attribute IDs must be accepted by a matching Btrfs receive implementation.
