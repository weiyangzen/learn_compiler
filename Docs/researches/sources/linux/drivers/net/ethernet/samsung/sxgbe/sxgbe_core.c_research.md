# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_core.c

## Purpose
`sxgbe_core.c` provides the MAC core operation table for Samsung SXGBE. It initializes core TX/RX configuration, manages MAC address registers, enables/disables TX/RX and RX queues, reads feature/version registers, handles EEE/LPI control, and toggles RX checksum offload.

## Important APIs/Data Structures
- `sxgbe_get_core_ops()` returns the static `core_ops` table.
- `core_ops` implements `struct sxgbe_core_ops` callbacks from `sxgbe_common.h`.
- Register access uses `readl()`/`writel()` and register/mask definitions from `sxgbe_reg.h`.
- EEE/LPI return flags use constants from `sxgbe_common.h`, such as `TX_ENTRY_LPI_MODE` and `RX_EXIT_LPI_MODE`.

## Control Flow
`sxgbe_core_init()` reads TX/RX config registers, enables TX jabber disable, RX jumbo packet support, and RX automatic pad/CRC stripping. IRQ status handling reads the core interrupt status register and, when the LPI bit is set, reads LPI control/status to clear status and translate entry/exit bits into driver flags.

MAC address setters/getters split or assemble six bytes across high/low address registers. TX/RX enable helpers set or clear the enable bit in config registers. Version and feature helpers read fixed hardware registers. Speed configuration clears speed bits and writes the selected speed field. RX queue helpers update queue enable state. EEE helpers enable/disable LPI automation, program LPI timers, set PHY link status, and toggle RX checksum offload.

## Dependencies
The file depends on Linux MMIO, netdevice, PHY headers, `sxgbe_common.h`, and `sxgbe_reg.h`. It does not allocate memory or interact directly with netdev state; callers pass only the MMIO base and simple values.

## Integration Points
The returned `core_ops` table is stored in `struct sxgbe_ops` by main driver code outside this file. Etthool and runtime paths use these callbacks indirectly for hardware initialization, link/speed changes, EEE setup, RX checksum configuration, and register feature discovery.

## Risks
Several callbacks are stubs (`dump_regs()` and `pmt()`), so callers expecting full debug dump or power management programming get no hardware action. RX queue enable/disable manipulates masks using `queue_num` and assumes register layout matches the shift. Speed programming accepts a raw `unsigned char` value with no validation here. EEE status read has side effects because reading the LPI status register clears bits.

## Test/Build Signals
Build signals are successful linkage through `sxgbe_get_core_ops()`. Runtime validation includes MAC address read/write, TX/RX enable state, hardware version/feature reads, speed changes, EEE enable/disable and LPI interrupt counters, RX checksum offload toggling, and RX queue enable behavior.
