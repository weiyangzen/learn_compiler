# Research: sources/linux/drivers/net/ethernet/renesas/sh_eth.h

## Purpose
This header defines the register indices, bit masks, descriptor formats, SoC capability data, and private runtime state used by the SuperH Ethernet driver in `sh_eth.c`. It provides the driver-local ABI between the generic implementation and the many supported Renesas Ethernet/GETHER variants.

## Important APIs/Data Structures
The first anonymous enum assigns logical register indices for E-DMAC, EtherC, TSU, and TSU forwarding/statistics registers. `SH_ETH_MAX_REGISTER_OFFSET` is deliberately last so ethtool register dumps can use stable indices. The second enum selects one of four register-offset layouts: gigabit, fast R-Car, fast SH4, and fast SH3/SH2.

Descriptor structures `struct sh_eth_txdesc` and `struct sh_eth_rxdesc` match the 20-byte hardware descriptor format. Bit enums define TX ownership/wrap/frame bits (`TD_TACT`, `TD_TDLE`, `TD_TFP*`) and RX ownership/wrap/frame/error bits (`RD_RACT`, `RD_RDLE`, `RD_RFP*`, `RD_RFS*`).

`struct sh_eth_cpu_data` is the SoC feature and policy table consumed by `sh_eth.c`. It includes reset/rate/duplex callbacks, register layout, interrupt masks, default register values, error masks, IRQ flags, and many one-bit capability flags. `struct sh_eth_private` is the per-netdev state object with platform pointers, register offsets, MMIO bases, rings, skb arrays, lock, NAPI, MDIO/PHY state, counters, and feature flags.

## Control Flow
The header has no executable flow, but its constants drive all important paths in `sh_eth.c`: probe selects a register layout and SoC capabilities, open initializes descriptors using the ring constants, interrupt handling uses EESR/EESIPR masks, RX/TX paths update descriptor ownership bits, TSU functions manipulate CAM/VLAN registers, and ethtool register dumps depend on the register-index ordering.

## Dependencies
The header relies on kernel networking and platform types being available in the including C file, including `struct net_device`, `struct napi_struct`, `struct platform_device`, `struct clk`, `struct mii_bus`, DMA address types, and PHY interface enums. It contains no includes of its own besides the include guard.

## Integration Points
`sh_eth.c` includes this header directly. The register indices map to offset arrays in that implementation, and the capability flags map to OF/platform SoC data tables. Public platform data from `<linux/sh_eth.h>` is converted into fields in `struct sh_eth_private`, while this header defines the internal state needed after probe.

## Risks
Register enum ordering is part of the ethtool register dump contract; adding entries in the wrong place can break userspace interpretation. The header contains duplicate entries in `enum ECSR_BIT` for `ECSR_MPD` and `ECSR_ICD`, which does not change values but increases maintenance risk. Descriptor structures are packed/aligned to hardware expectations, so field or alignment changes would break DMA. The many feature flags in `struct sh_eth_cpu_data` are easy to misconfigure for a new SoC.

## Test/Build Signals
Build signals are successful compilation of all SoC tables and netdev paths that use these register indices and descriptor structures. Runtime validation is indirect: descriptor ownership transitions must move packets, ethtool register dumps must skip invalid registers, TSU filters must program expected CAM entries, and SoC-specific paths must avoid invalid-register warnings.
