# Research: sources/linux/fs/ocfs2/cluster/ocfs2_heartbeat.h

## Purpose
This header defines the on-disk heartbeat block format shared by OCFS2 kernel heartbeat code and userspace-facing tooling.

## Important APIs and Data Structures
`struct o2hb_disk_heartbeat_block` contains the heartbeat sequence timestamp, node number, padding, CRC checksum, generation number, and dead-timeout value in milliseconds. Multi-byte fields use little-endian on-disk types.

## Control Flow
Heartbeat writers fill the structure, set `hb_cksum` last after computing CRC over the block with the checksum field zeroed, and write it into the local node's slot. Readers verify the checksum, compare sequence and generation against prior samples, and use `hb_dead_ms` to detect inconsistent cluster heartbeat thresholds.

## Dependencies
The header depends only on fixed-width kernel integer/endian types supplied by surrounding includes. The implementation using this format lives in `heartbeat.c`.

## Integration Points
`heartbeat.c` maps each node slot in a heartbeat region to this structure. User-space cluster tools and disk inspection utilities must preserve this layout to interoperate with the kernel module.

## Risks
Changing the layout or field sizes would break on-disk compatibility. The checksum only covers the block as interpreted by heartbeat code, so writers must maintain the zero-before-CRC convention. Node numbers are single byte and must remain within `O2NM_MAX_NODES`.

## Test and Build Signals
Build signals include successful compilation wherever the disk structure is included. Runtime signals include heartbeat slots whose CRC verifies, generation changes causing expected membership transitions, and `hb_dead_ms` matching local threshold-derived timeouts.
