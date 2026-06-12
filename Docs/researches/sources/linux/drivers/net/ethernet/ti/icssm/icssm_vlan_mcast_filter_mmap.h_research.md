# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_vlan_mcast_filter_mmap.h

## Purpose
`icssm_vlan_mcast_filter_mmap.h` defines firmware memory-map constants and command values for ICSSM VLAN and multicast filtering. The listed code primarily uses its multicast EMAC offsets and values, while the header also documents VLAN and LRE/switch filter locations.

## Important APIs/Data Structures
- Multicast enable/disable and host-receive allow/not-allow values for EMAC firmware.
- Multicast table, mask, control, override-status, and drop-counter sizes and offsets.
- VLAN filter table size, control byte/drop counter offsets, control-bit positions, VID range, and add/remove command values.
- LRE multicast and VLAN table/control offsets.
- No C structs or functions are defined; the file is a macro-only memory-map contract.

## Control Flow
The header has no executable flow. `icssm_prueth.c` uses these constants to disable/enable multicast filtering, reset the multicast table, write the hash mask, and allow or disallow individual hash bins during `ndo_set_rx_mode` and switchdev MDB operations.

## Dependencies
No explicit external includes are required. It assumes the including driver has access to normal integer types and performs width-correct MMIO writes.

## Integration Points
Directly integrates host multicast/VLAN logic with PRU firmware DRAM layouts. Multicast constants are used by the EMAC core and switchdev MDB paths. VLAN constants are available for firmware features even though VLAN filter command logic is not implemented in the listed files.

## Risks
Offset and size mismatches can corrupt firmware DRAM. Multicast filtering uses a six-byte XOR mask hash with 256 bins, so collisions are expected and must be handled conservatively. Some comments contain small wording/bit-number mistakes, so the macro names and firmware documentation should be treated as authoritative during changes. VLAN constants are easy to misuse because command semantics and bitmap layout are only represented as raw offsets.

## Test/Build Signals
Build validation is indirect through `icssm_prueth.c` and `icssm_switchdev.c`. Runtime signals include correct multicast reception in normal, all-multicast, promiscuous, bridge MDB add/delete, and hash-collision cases. VLAN filtering would need firmware-specific tests if code starts using the VLAN command macros.
