# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-ethtool.c

## Purpose
This file implements ethtool support for the XLGMAC driver: driver info, message level, channel reporting, coalescing configuration, and statistics strings/values.

## Important APIs/Data Structures
The public API is `xlgmac_get_ethtool_ops()`, returning a static `struct ethtool_ops`. `struct xlgmac_stats_desc` maps ethtool statistic names to offsets in `struct xlgmac_pdata.stats`. The stats table covers MMC TX/RX counters plus driver-maintained counters such as TSO, VLAN, NAPI, and fatal bus errors.

## Control Flow
Ethtool queries call helpers through `xlgmac_ethtool_ops`. Driver info decodes hardware version fields. Coalesce get returns private RX/TX settings; set validates RX interrupt watchdog range, RX frame count, and TX frame count, then programs hardware coalescing through hw ops. Stats retrieval refreshes MMC counters and copies each `u64` at its recorded offset to the ethtool buffer.

## Dependencies
It depends on the Linux ethtool API, `dwc-xlgmac.h` stats layout, hardware ops for coalescing and MMC stats, and register bitfield definitions for version decoding.

## Integration Points
`dwc-xlgmac-common.c` installs these ops on the netdev during initialization. `dwc-xlgmac-hw.c` implements the hardware callbacks used for coalescing and statistics refresh.

## Risks
The offset-based stats table assumes each referenced field is a `u64`; layout changes must preserve this. Coalescing validation rejects invalid values but does not document device-specific units. TX coalescing hardware programming is currently a no-op in the hw file.

## Test/Build Signals
Run `ethtool -i`, `ethtool -c`, `ethtool -C`, `ethtool -l`, `ethtool -S`, and message-level changes on a registered device. Build catches API signature compatibility with the kernel ethtool version.
