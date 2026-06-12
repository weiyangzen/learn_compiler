# Research: sources/linux/drivers/net/ethernet/sun/sunqe.c

## Purpose
This file implements the Sun QuadEthernet 10baseT SBUS card driver. It manages one QEC global controller with up to four per-channel AMD MACE Ethernet ports, including platform probing, shared interrupt dispatch, descriptor/buffer initialization, RX/TX paths, multicast filters, link reporting, and module cleanup.

## Important APIs/Data Structures
The driver uses `struct sunqec` for the shared QEC controller and `struct sunqe` for each channel, both defined in `sunqe.h`. Netdev operations are collected in `qec_ops`: open, stop, start_xmit, set_rx_mode, tx_timeout, set_mac_address, and validate_addr. Ettool support provides driver info and link state.

Important internal routines are `qec_global_reset`, `qe_stop`, `qe_init_rings`, `qe_init`, `qe_is_bolixed`, `qe_rx`, `qe_tx_reclaim`, `qec_interrupt`, `qe_start_xmit`, `qe_set_multicast`, `qec_init_once`, `get_qec`, `qec_ether_init`, and the platform driver probe/remove functions.

## Control Flow
Module initialization registers a platform driver matching OF nodes named `qe`. Probe allocates a netdevice for each channel, finds or creates the parent QEC, maps channel and MACE registers, allocates coherent descriptor and packet-buffer memory, resets the channel, installs netdev/ethtool operations, and registers the netdevice.

The parent QEC is initialized once: global registers are mapped, MACE mode is verified, the controller is reset, burst sizes and local-memory partitions are configured, and the shared IRQ is requested. The shared interrupt reads QEC global status, walks four channels, reads per-channel status for signaled ports, handles error bits, runs RX processing, and reclaims TX descriptors when TX interrupts are enabled.

Opening a channel sets the base MACE config and calls `qe_init`. Initialization resets MACE and QEC channel state, programs descriptor pointers, masks/unmasks interrupts, partitions QEC local memory, configures MACE TP mode, writes the station address and logical filter, initializes rings, waits briefly for link, clears counters, and reloads multicast state. TX copies SKB data into a fixed coherent TX buffer, publishes one descriptor, kicks the channel, and uses lazy reclaim until the queue fills. RX copies received data from coherent RX buffers into fresh SKBs and returns descriptors to hardware.

## Dependencies
The file depends on SBUS/Open Firmware platform devices, SBUS MMIO accessors, DMA coherent allocation, idprom MAC address, Linux netdevice and ethtool APIs, CRC multicast hashing, interrupt handling, and the register/descriptor definitions in `sunqe.h`.

## Integration Points
It binds to the SBUS platform device tree and exposes each QE channel as a netdevice. The QEC parent object is shared through `platform_get_drvdata` on the parent platform device and a module-global list used for IRQ/global-resource cleanup at module exit.

## Risks
The shared IRQ and parent-controller lifetime are coupled to per-channel probes, so parent cleanup must wait until all channel devices are removed. TX uses fixed-size coherent buffers and does not explicitly validate oversized SKBs in `qe_start_xmit`; it relies on netdevice MTU constraints. Hardware errors often trigger full channel reinitialization. The RX path always copies packets and drops when SKB allocation fails. Register reset loops use finite polling and fail hard if hardware does not clear reset bits.

## Test/Build Signals
Build coverage requires the SBUS/platform environment for `sunqe`. Runtime checks should cover QEC parent creation, four-channel interrupt dispatch, open/close reset paths, RX packet copy and descriptor return, TX queue stop/wake behavior, tx_timeout reset, multicast/promiscuous filter programming, and link reporting through `MREGS_PHYCONFIG_LSTAT`.
