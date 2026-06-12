# Research: sources/linux/drivers/net/ethernet/ibm/emac/tah.c

## Purpose

`tah.c` implements the TAH helper block for IBM EMAC, used mainly for checksum-assist support and transmit FIFO configuration on capable SoCs.

## Important APIs/Data Structures

- `tah_attach()` and `tah_detach()` maintain a protected user count.
- `tah_reset()` resets the TAH block, waits for reset completion, then programs CVR, threshold, 10 KB TX FIFO, discard-TCP-fragment behavior, and interrupt generation disable.
- `tah_get_regs_len()` and `tah_dump_regs()` provide ethtool register-dump integration.
- `tah_probe()` allocates `struct tah_instance`, initializes its mutex, maps registers, stores driver data, and performs initial reset.
- `tah_driver` binds `"ibm,tah"` and legacy `type = "tah"` nodes.

## Control Flow

The EMAC core registers the TAH platform driver before the EMAC driver. TAH probe initializes the hardware. EMAC probe attaches to TAH if its device-tree phandle exists, enables checksum/SG netdev features, and selects TAH-specific TX error masks. EMAC configure calls `tah_reset()` on each MAC reconfiguration. EMAC remove or probe failure calls `tah_detach()`.

## Dependencies

The file depends on platform/OF matching, MMIO access, and local `emac.h`/`core.h` definitions for ethtool subheaders and feature integration.

## Integration Points

`core.c` uses TAH presence to advertise `NETIF_F_IP_CSUM`, `NETIF_F_SG`, and `NETIF_F_RXCSUM`; to set `EMAC_TX_CTRL_TAH_CSUM` on checksum-partial TX packets; to mark clean RX checksums; and to include TAH registers in ethtool dumps.

## Risks

Reset is a busy wait with only a logged timeout, so later EMAC configuration may continue after a failed TAH reset. Attach/detach only maintain a count and do not validate channel-specific state. TAH settings are hard-coded for a 10 KB FIFO and maximum MTU assumptions.

## Test/Build Signals

Build requires `CONFIG_IBM_EMAC_TAH` for real support. Runtime signals include TAH initialization logs, EMAC netdev hardware checksum features present, checksum-partial TX succeeding, RX checksum accounting, no TAH reset timeout messages, and ethtool dumps containing the TAH component.
