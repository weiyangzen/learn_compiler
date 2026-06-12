# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/fec.h

## Purpose
Defines FEC-specific constants used by the `fs_enet` FEC MAC backend and FEC MDIO provider.

## Important APIs/data structures
The file provides multicast limit `FEC_MAX_MULTICAST_ADDRS`, interrupt event bits such as `FEC_ENET_TXF`, `FEC_ENET_RXF`, `FEC_ENET_MII`, and error bits, Ethernet control bits such as `FEC_ECNTRL_ETHER_EN`, receive control flags such as `FEC_RCNTRL_MII_MODE` and `FEC_RCNTRL_RMII_MODE`, transmit control flags, and `FEC_RESET_DELAY`.

## Control flow
No executable flow exists; the constants are consumed by FEC register programming and polling loops.

## Dependencies
This header is standalone within the fs_enet subset. It must stay consistent with the FEC register layout in `fs_enet.h`.

## Integration points
`mac-fec.c` uses the event, receive/transmit control, reset, and multicast constants. `mii-fec.c` uses `FEC_ENET_MII`, `FEC_RCNTRL_MII_MODE`, and control bits to initialize and operate the MDIO management interface.

## Risks
These are hardware ABI bit values. A wrong mask can break interrupt handling, MII transactions, duplex/RMII setup, or graceful shutdown.

## Test/build signals
Compile-time signal is inclusion by FEC backend/provider files. Runtime signals are FEC interrupts being acknowledged, MII reads/writes completing, and MAC restart/stop behaving without timeout warnings.
