# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0_internal.h

## Purpose
`hw_atl_a0_internal.h` defines A0-specific hardware constants used by the A0 operation implementation, including MTU, ring counts, descriptor sizes, MAC filter ranges, interrupt masks, descriptor bit masks, buffer sizing, RSS sizing, firmware semaphore IDs, RX writeback bits, firmware version, and descriptor count limits.

## Important APIs/Data Structures
- MTU/ring constants: `HW_ATL_A0_MTU_JUMBO`, TX/RX ring counts, max rings, TXD/RXD sizes.
- MAC/filter ranges: `HW_ATL_A0_MAC`, `_MAC_MIN`, `_MAC_MAX`.
- Interrupt constants: `HW_ATL_A0_ERR_INT`, `HW_ATL_A0_INT_MASK`.
- TX descriptor masks for descriptor type, buffer length, done/EOP, context, VLAN/FCS/IP/TCP/UDP checksum, LSO, writeback, VXLAN, IPv6, and TCP.
- MPI register addresses and speed bit masks.
- Buffer/RSS/TC constants and min/max descriptor counts.

## Control Flow
The header contains constants only. They drive descriptor formatting, hardware capability initialization, interrupt programming, QoS buffer setup, RSS table packing, and ring bounds in `hw_atl_a0.c`.

## Dependencies
It includes `../aq_common.h` for common constants such as descriptor alignment and configuration sizes.

## Integration Points
`hw_atl_a0.c` uses these constants to populate A0 caps and program registers/descriptors. Generic NIC/ring code indirectly relies on descriptor sizes and max ring counts through the caps exported by A0.

## Risks
- Descriptor masks must match hardware layout exactly; incorrect masks corrupt TX descriptors.
- `HW_ATL_A0_MIN_TXD` uses the RX minimum macro in the capability macro path, so descriptor minimum assumptions should be checked carefully.
- Ring/filter limits constrain generic configuration; callers must clamp values before programming hardware.

## Test/Build Signals
Build success verifies all constants are syntactically valid and referenced names exist. Runtime signals include valid descriptor sizes, RSS table programming, interrupt masking, and ring counts on A0 hardware.
