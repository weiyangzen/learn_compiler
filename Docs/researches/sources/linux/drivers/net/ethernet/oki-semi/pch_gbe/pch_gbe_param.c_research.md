# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_param.c

## Purpose
`pch_gbe_param.c` validates and applies module parameters for the PCH Gigabit Ethernet driver. It converts user-supplied descriptor counts, speed/duplex/autonegotiation, flow control, and checksum offload settings into adapter, MAC, PHY, and netdev feature state.

## Important APIs/Data Structures
Module parameters include `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, `XsumRX`, and `XsumTX`. `struct pch_gbe_option` describes an option's type, valid range or list, default value, and error behavior. Lookup lists define supported speeds, duplex values, advertised autonegotiation masks, and flow-control modes.

The public entry point is `pch_gbe_check_options(struct pch_gbe_adapter *adapter)`. Internal helpers include `pch_gbe_validate_option` and `pch_gbe_check_copper_options`.

## Control Flow
`pch_gbe_check_options` validates TX/RX descriptor counts, applies defaults, and rounds counts to hardware descriptor multiples. It then calls `pch_gbe_check_copper_options` to handle PHY-facing settings. Copper option handling validates speed and duplex combinations, determines whether autonegotiation is enabled or forced, adjusts advertised capabilities, applies flow-control defaults, and configures RX/TX checksum offload feature bits.

## Dependencies
This file depends on constants and structures from `pch_gbe.h`, module parameter macros, netdev feature bits, MII/autonegotiation conventions, and logging through the adapter netdev. It also depends on descriptor minimum/default/maximum constants and flow-control constants from the shared header.

## Integration Points
Probe in `pch_gbe_main.c` calls `pch_gbe_check_options` after software/PHY initialization and before the final hardware reset and registration. The resulting values are consumed later by open, reset, watchdog link setup, ethtool, and the TX/RX paths.

## Risks
Invalid or inconsistent speed/duplex/autonegotiation combinations can leave users with unexpected forced modes or defaults. Descriptor counts are rounded to hardware multiples, so exact requested counts may not be honored. Module parameters are global rather than per-device, which matters on systems with multiple matching NICs. Feature defaults must stay consistent with hardware limitations documented in TX/RX checksum paths.

## Test/Build Signals
Build signals include successful module parameter registration and no missing constants from `pch_gbe.h`. Runtime tests should load the module with default parameters, boundary descriptor counts, invalid descriptor counts, each supported flow-control mode, forced speed/duplex combinations, autonegotiation masks, and checksum offload toggles, then verify resulting ethtool and netdev feature state.
