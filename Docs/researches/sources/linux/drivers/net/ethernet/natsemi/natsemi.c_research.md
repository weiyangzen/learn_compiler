# Research: sources/linux/drivers/net/ethernet/natsemi/natsemi.c

## Purpose
`natsemi.c` is a PCI Ethernet driver for National Semiconductor DP8381x devices, primarily DP83815/DP83816-class 10/100 adapters. It manages PCI probing, EEPROM-derived MAC setup, internal/external PHY handling, NAPI RX/TX descriptor rings, multicast filtering, ethtool operations, wake-on-LAN, a DSP configuration workaround, and suspend/resume handling.

## Important APIs/Data Structures
`struct netdev_desc` is the hardware descriptor format with next descriptor, command/status, buffer address, and software-use fields. `struct netdev_private` is the driver state: RX/TX rings and DMA addresses, NAPI instance, media timer, PCI device and I/O mapping, ring producer/consumer indices, RX buffer sizing, PHY configuration, WOL and filter state, saved PCI/clock state, EEPROM size, and the main spinlock. `natsemi_netdev_ops` binds open, close, TX, stats, RX mode, MTU, MII ioctl, timeout, MAC address, and netpoll operations. `ethtool_ops` exposes registers, EEPROM, WOL, message level, link settings, and autonegotiation reset.

## Control Flow
`natsemi_probe1()` enables the PCI device, restores D0 power state if needed, requests BARs, maps I/O, reconstructs the MAC address from EEPROM, initializes driver state and NAPI, resets/reloads the chip, selects internal or external PHY, sets netdev and ethtool operations, initializes media settings, registers the netdev, and creates the `dspcfg_workaround` sysfs attribute.

`netdev_open()` resets the chip, requests a shared IRQ, allocates a coherent combined RX/TX descriptor block, enables NAPI, initializes rings and registers under the lock, writes the current MAC filter entries, starts the queue, and starts the media/OOM timer. Interrupts read and acknowledge `IntrStatus`, disable device interrupts, and schedule NAPI. `natsemi_poll()` handles RX, TX completion, abnormal events, and re-enables interrupts after `napi_complete_done()`. `netdev_rx()` consumes descriptors, copies small packets if `rx_copybreak` applies, replaces consumed RX buffers, handles RX state-machine reset for multi-buffer errors, and restarts RX. `start_tx()` maps a packet, assigns descriptor ownership, advances `cur_tx`, stops the queue when near full, and kicks TX.

Close disables NAPI and interrupts, enters `hands_off`, stops timers and chip engines, updates stats, drains/free rings, and either enters WOL RX mode or restores `ClkRun`. Suspend/resume reuse the same `hands_off`, ring drain, WOL, and reinitialization rules.

## Dependencies
The driver depends on PCI, DMA mapping, NAPI, timers, MII helpers, ethtool link-mode conversion, CRC32 multicast hashing, sysfs device attributes, and generic netdev APIs. Hardware access is through memory-mapped registers defined in this file; EEPROM and external MII are bit-banged through `EECtrl`.

## Integration Points
The PCI ID table binds National Semiconductor vendor/device `0x0020` variants and an Aculab board special case. Netdev integration is through `register_netdev()`, `napi_schedule`, `netif_carrier_*`, and queue control. User-facing integration includes ethtool register/EEPROM/WOL/link operations, MII ioctls, module parameters (`debug`, `mtu`, `rx_copybreak`, `dspcfg_workaround`, `options`, `full_duplex`), and the writable `dspcfg_workaround` sysfs attribute.

## Risks
Reading `IntrStatus` acknowledges interrupts, so ordering with NAPI and disabled interrupts is delicate. `hands_off` synchronization protects suspend/close paths; missing checks can touch hardware while unavailable. PHY handling contains several hardware-specific workarounds, including DSPCFG repair and internal PHY relocation before external MII scans. RX refill can enter OOM mode and relies on the timer to recover. MTU changes while running stop and reinitialize RX under IRQ disable and lock coverage.

## Test/Build Signals
Build signals include successful compilation with PCI, ethtool, MII, NAPI, sysfs, and optional netpoll support. Runtime signals include PCI probe logs with board name/MAC/port, sysfs attribute creation, successful `netdev_open()`, NAPI RX/TX traffic, link-change messages, ethtool register/EEPROM/WOL output, MTU changes across the documented 64 to 2024 range, and suspend/resume or close paths without DMA leaks.
