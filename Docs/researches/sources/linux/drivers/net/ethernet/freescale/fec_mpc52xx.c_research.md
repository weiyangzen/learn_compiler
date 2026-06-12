# Research: sources/linux/drivers/net/ethernet/freescale/fec_mpc52xx.c

## Purpose

`fec_mpc52xx.c` is the dedicated Ethernet driver for the MPC5200/MPC52xx FEC block. Unlike the newer `fec_main.c` path, it uses BestComm DMA tasks for Rx and Tx, big-endian register accessors, and MPC52xx-specific FIFO/control register programming. It registers the main netdev platform driver and, when configured, registers the companion MPC52xx MDIO driver before the MAC driver.

## Important APIs/data structures

- `struct mpc52xx_fec_priv` stores the netdev, duplex/speed/link state, IRQs, mapped FEC register block, BestComm Rx/Tx tasks, spinlock, ethtool message level, MDIO speed, PHY node, and seven-wire mode flag.
- Netdev operations include open/close, start_xmit, multicast mode, MAC address setting, validation, PHY ioctl, tx timeout, stats, and optional netpoll polling.
- Ettool operations expose link state, message level, timestamp info through the generic helper, and PHY link settings.
- BestComm APIs (`bcom_fec_rx_init`, `bcom_fec_tx_init`, `bcom_prepare_next_buffer`, `bcom_submit_next_buffer`, `bcom_retrieve_buffer`, `bcom_enable`, `bcom_disable`, reset/release helpers) are the DMA engine interface.

## Control flow

- Probe flow: `mpc52xx_fec_probe()` allocates a netdev/private area, parses the memory resource from OF, reserves and maps the FEC register block, initializes BestComm Rx/Tx tasks using FIFO addresses, maps the control IRQ and BestComm task IRQs, obtains MAC address from DT or hardware registers, sets random fallback if invalid, initializes speed/duplex/MDIO speed and optional PHY node/seven-wire mode, initializes hardware and stats, registers the netdev, and stores driver data.
- Open flow: `mpc52xx_fec_open()` connects the PHY if present, requests control/Rx/Tx IRQs, resets BestComm tasks, allocates and submits a full Rx buffer ring, enables BestComm tasks, starts the FEC hardware, and starts the netdev queue.
- Tx flow: `mpc52xx_fec_start_xmit()` checks BestComm Tx queue fullness, prepares a DMA descriptor, maps the SKB data for device access, timestamps the SKB in software, submits the buffer to BestComm, and stops the netdev queue if the DMA queue becomes full. `mpc52xx_fec_tx_interrupt()` reclaims completed Tx buffers, unmaps DMA, consumes SKBs, and wakes the queue.
- Rx flow: `mpc52xx_fec_rx_interrupt()` retrieves completed Rx buffers, drops and requeues on descriptor errors, allocates a replacement SKB, submits the replacement to hardware, unmaps the completed buffer, trims CRC, sets protocol, optionally defers Rx timestamping, and delivers with `netif_rx()`.
- Error/reset flow: control interrupt clears non-MII events and resets the MAC/BestComm tasks on FIFO errors. Tx timeout also resets the device under the spinlock.
- Close/remove flow: close stops queue/hardware, drains/free Rx buffers, releases IRQs, and disconnects PHY. Remove unregisters netdev, releases PHY node/IRQ mapping/BestComm tasks/ioremap/mem region/netdev.
- PM flow: suspend calls close when running; resume reinitializes hardware/stats and reopens if the netdev is running.

## Dependencies

- Depends on MPC52xx platform headers and big-endian I/O helpers (`in_be32`, `out_be32`).
- Depends on BestComm FEC DMA support headers and runtime task APIs.
- Uses Linux netdev, phylib, OF address/IRQ/MDIO helpers, ethtool, SKB, DMA mapping, and CRC32.
- Includes `fec_mpc52xx.h` for register layout and bit definitions.

## Integration points

- OF compatibles are `"fsl,mpc5200b-fec"`, `"fsl,mpc5200-fec"`, and `"mpc5200-fec"`.
- Optional PHY integration uses `phy-handle` and `of_phy_connect()`; no PHY means the driver can still run with static current-speed properties.
- The module registers an array of platform drivers: the MDIO driver from `fec_mpc52xx_phy.c` first when `CONFIG_FEC_MPC52xx_MDIO` is set, then the MAC driver.
- Hardware stats are read directly from RMON/IEEE counters in the mapped FEC register block.

## Risks

- BestComm queue ownership and SKB lifetimes are tightly coupled; failed replacement SKB allocation reuses the same Rx buffer and drops the packet.
- `mpc52xx_fec_set_mac_address()` does not validate the new address itself; validation is expected through `ndo_validate_addr` or caller discipline.
- The stop path waits up to two seconds for Tx queue drain only when sleeping is allowed; reset paths call it with `may_sleep=false`, so in-flight buffers depend on subsequent BestComm reset/free handling.
- Control IRQ deliberately ignores MII events because MDIO is handled separately; mixing MDIO and MAC interrupt handling would risk lost management completions.
- Register layout and big-endian access are MPC52xx-specific; using this code on a mismatched FEC block would corrupt register programming.

## Test/build signals

- Build requires BestComm FEC support and MPC52xx platform headers; optional MDIO driver inclusion depends on `CONFIG_FEC_MPC52xx_MDIO`.
- Probe-time signals include successful resource parsing, memory reservation/ioremap, BestComm task initialization, IRQ mapping, MAC selection, and netdev registration.
- Runtime signals include BestComm Rx/Tx interrupts firing, `netif_wake_queue()` after Tx completion, hardware stats changing, and no FIFO error reset loops.
- PM test signal is suspend/resume preserving the ability to close/reopen the running netdev.
