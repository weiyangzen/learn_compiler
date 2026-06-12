# Research: sources/linux/drivers/net/ethernet/smsc/smc91x.c

## Purpose

`smc91x.c` is the platform-driver implementation for SMSC/SMC 91C9x and 91C1xxx Ethernet controllers. It supports bank-switched SMC91x hardware across platform, ACPI, and optional Device Tree descriptions, abstracts bus width through `smc91x.h`, handles the chip's internal packet memory/MMU, manages MII PHY configuration, and exposes netdev and ethtool operations.

## Important APIs And Data Structures

- `module_platform_driver(smc_driver)` registers a platform driver named `smc91x` with probe/remove and suspend/resume callbacks.
- `struct smc_local` comes from `smc91x.h` and carries register base, data window, platform configuration, locks, tasklet, PHY work, MII state, current TCR/RCR/RPC modes, pending Tx skb, DMA state for supported PXA builds, GPIO descriptors, and debug flags.
- `smc_netdev_ops` implements open/close, transmit, timeout, multicast mode, MAC address validation/change, and optional netpoll.
- `smc_ethtool_ops` implements driver info, message level, NWay reset, EEPROM read/write, link state, and link settings for both MII PHY and fixed 10BT-style operation.
- `smc91x_acpi_match` and, for built-in OF, `smc91x_match` bind ACPI ID `LNRO0003` and compatibles `smsc,lan91c94` / `smsc,lan91c111`.
- Module parameters `nowait` and `watchdog` control bus wait-state behavior and Tx timeout length.

## Control Flow

1. `smc_drv_probe()` allocates an Ethernet device, merges platform data, Device Tree properties, or compile-time bus capabilities into `lp->cfg`, requests the main register resource, gets the IRQ, requests optional attribute space, enables/reset the chip if attribute space exists, maps registers, calls `smc_probe()`, and optionally maps a separate 32-bit data chip-select resource.
2. `smc_probe()` verifies the bank-select signature and chip revision, reads the MAC address, resets and shuts down the chip, sets netdev/ethtool callbacks, initializes the Tx tasklet and PHY work item, detects MII PHYs for LAN91C111-class chips, requests the IRQ, optionally configures PXA DMA, registers the netdev, and prints device details.
3. `smc_open()` initializes TCR/RCR/RPC modes, resets and enables the MAC, configures PHY autonegotiation or fixed 10BT carrier checking, and starts the network queue.
4. `smc_hard_start_xmit()` asks the chip MMU to allocate internal packet memory. If allocation is immediate, `smc_hardware_send_pkt()` copies the skb into chip memory and enqueues it; otherwise it stops the queue and waits for an allocation interrupt.
5. `smc_interrupt()` masks interrupts, loops through Tx, Rx, allocation, Tx-empty, Rx-overrun, EPH, and PHY events, dispatches the Tx tasklet when memory becomes available, restores the packet pointer and interrupt mask, and returns handled unconditionally to avoid a race with Tx-empty IRQs.
6. `smc_rcv()` reads packet status/length from chip memory, releases bad packets, copies good packets into a newly allocated skb, releases the packet from the MMU, and passes it to `netif_rx()`.
7. `smc_phy_configure()` runs in workqueue context, resets the PHY, configures PHY interrupts and advertised capabilities, starts autonegotiation or fixed media, and updates carrier/duplex through MII helpers.
8. `smc_close()`, `smc_drv_remove()`, suspend, and resume stop queues, shut down the MAC, kill tasklets, power down PHYs, free IRQ/resources, and restore device state after resume.

## Dependencies

- Depends on `smc91x.h` for bus-width accessors, register constants, `struct smc_local`, platform data flags, and SMC91x helper macros.
- Uses platform device resources, optional ACPI/Device Tree matching, optional GPIO descriptors, request/release memory regions, IRQ APIs, spinlocks, tasklets, workqueues, MII helpers, ethtool, CRC32, skbuff, and netdevice core.
- Conditional paths depend on platform symbols such as `CONFIG_ASSABET_NEPONSET`, `CONFIG_ARCH_PXA`, `SMC_USE_PXA_DMA`, `CONFIG_NET_POLL_CONTROLLER`, and built-in `CONFIG_OF`.

## Integration Points

- Platform firmware supplies memory resources named `smc91x-regs`, optional `smc91x-attrib`, optional `smc91x-data32`, an IRQ, and optional DT properties such as `reg-io-width`, `reg-shift`, `pxa-u16-align4`, `power-gpios`, and `reset-gpios`.
- The networking stack uses `smc_netdev_ops`; MII and EEPROM operations are exposed through ethtool.
- PHY state integrates with generic MII helpers via `lp->mii.mdio_read` and `.mdio_write`.
- The driver uses a high-priority tasklet for deferred packet copy into the chip's internal memory after MMU allocation.
- Suspend/resume paths call the same reset/enable/PHY configuration routines used by open and probe.

## Risks

- Register access is bank-switched; any path that switches banks without holding the expected lock can corrupt concurrent interrupt, tasklet, or PHY work.
- Tx is unusual because packets are first copied into internal controller RAM allocated by the chip MMU, so memory allocation interrupts and pending skb ownership are race-prone.
- The driver supports many platform bus-width and resource variants; incorrect platform data or DT properties can select invalid 8/16/32-bit access.
- PHY reset/configuration can sleep, forcing workqueue use and careful cancellation during close, shutdown, and powerdown.
- EEPROM write support is exposed through ethtool, so bad offsets or interrupted writes can alter device nonvolatile state.

## Test/Build Signals

- Build coverage should include `CONFIG_SMC91X` with and without OF, netpoll, and representative architecture conditionals when possible.
- Probe validation should confirm bank signature, recognized revision string, MAC readout, IRQ request, PHY detection, and netdev registration.
- Runtime validation should cover interface up/down, Tx memory allocation immediate and deferred paths, Rx packet release, multicast/promiscuous filtering, MII link settings, EEPROM read/write, Tx timeout reset, suspend/resume, and platform remove.
- Platform tests need at least one 16-bit resource configuration and any available 8-bit/32-bit or separate data-chip-select variant because the access abstraction is central to correctness.
