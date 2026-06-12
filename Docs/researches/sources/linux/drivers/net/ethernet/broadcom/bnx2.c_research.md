# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2.c

## Purpose

`bnx2.c` is the Linux PCI Ethernet driver implementation for Broadcom/QLogic NetXtreme II BCM5706, BCM5708, BCM5709, and BCM5716 adapters. It binds PCI IDs to a `net_device`, maps device registers, loads external MIPS/RV2P firmware, initializes chip contexts and DMA rings, services TX/RX interrupts through NAPI, manages PHY/link state, exposes ethtool and MII control surfaces, supports Wake-on-LAN/power management, and handles PCI error recovery.

The file is the operational center of the driver. It contains module metadata and firmware names, board and flash tables, CNIC offload glue when `CONFIG_CNIC` is enabled, all open/close/reset paths, the packet transmit and receive datapaths, diagnostics, and the `pci_driver` registration.

## Important APIs and Data Structures

- Module and PCI registration: `MODULE_FIRMWARE`, `module_param(disable_msi)`, `bnx2_pci_tbl`, `bnx2_pci_driver`, and `module_pci_driver()` define device matching and driver lifetime.
- Netdev entry points: `bnx2_netdev_ops` wires `.ndo_open`, `.ndo_start_xmit`, `.ndo_stop`, `.ndo_get_stats64`, `.ndo_set_rx_mode`, `.ndo_eth_ioctl`, `.ndo_set_mac_address`, `.ndo_change_mtu`, `.ndo_set_features`, and `.ndo_tx_timeout`.
- Ettool entry points: `bnx2_ethtool_ops` exposes driver info, register dumps, WOL, EEPROM/NVRAM access, coalescing, ring sizing, pause parameters, self-tests, string/stat tables, LED identification, channel counts, and link settings.
- Core private state: the implementation assumes `struct bnx2`, `struct bnx2_napi`, `struct bnx2_tx_ring_info`, `struct bnx2_rx_ring_info`, `struct bnx2_irq`, `struct flash_spec`, descriptor types, firmware file structures, status blocks, and statistics blocks are defined by included local headers.
- Ring resources: TX uses coherent descriptor rings plus software SKB tracking; RX uses normal buffers and optional page rings for jumbo/split packets. Producer/consumer indices use BNX2 ring macros and explicit wrap handling.
- Firmware and shared memory: `bnx2_request_firmware()`, `load_cpu_fw()`, `load_rv2p_fw()`, `bnx2_fw_sync()`, `bnx2_shmem_rd()`, and `bnx2_shmem_wr()` coordinate with adapter firmware through mailbox/shared-memory registers.
- Hardware access helpers: `BNX2_RD`, `BNX2_WR`, `BNX2_WR16`, indirect register helpers, context writes, MDIO PHY reads/writes, and NVRAM access routines form the low-level control API inside this file.
- Optional CNIC integration: when `CONFIG_CNIC` is enabled, `bnx2_cnic_probe()`, `bnx2_register_cnic()`, `bnx2_unregister_cnic()`, `bnx2_cnic_start()`, and `bnx2_cnic_stop()` publish device control, status block, IRQ, and iSCSI-capability information.

## Control Flow

Probe begins in `bnx2_init_one()`, which allocates a multi-queue Ethernet device, calls `bnx2_init_board()`, assigns netdev and ethtool operations, records PCI driver data, waits for in-flight DMA in kdump kernels, sets hardware feature flags, registers the netdev, and logs the board/chip/bus identity. `bnx2_init_board()` performs PCI enable/resource request, MMIO mapping, endian/window setup, chip and bus capability detection, DMA mask selection, NVRAM initialization, firmware/shared-memory validation, MAC and firmware-version discovery, default ring/coalescing/link settings, PHY/media flag selection, WOL capability setup, MSI/MSI-X capability handling, statistics block allocation, timer/work initialization, and optional CNIC capability discovery.

Open starts at `bnx2_open()`. It requests firmware, disables interrupts, chooses INTx/MSI/MSI-X mode, initializes/enables NAPI, allocates DMA resources, requests IRQs, initializes the NIC, starts the periodic timer, clears interrupt suppression, enables interrupts, optionally verifies MSI delivery and falls back to INTx, then starts TX queues. Failure unwinds NAPI, IRQs, SKBs, memory, and firmware.

NIC initialization is layered. `bnx2_init_nic()` calls `bnx2_reset_nic()`, then initializes PHY and link under `phy_lock`. `bnx2_reset_nic()` resets the chip, frees stale SKBs, initializes the chip, and initializes all rings. `bnx2_reset_chip()` waits for DMA completion, syncs reset intent with firmware, asserts hardware reset using chip-specific paths, verifies endian mode, waits for firmware initialization, refreshes firmware capabilities, applies errata, and configures MSI-X table windows. `bnx2_init_chip()` programs DMA, context memory, on-chip CPUs, NVRAM, MAC, MTU/RBUF settings, status/statistics DMA addresses, interrupt coalescing, RSS/TSS, receive filters, and firmware reset completion.

TX begins in `bnx2_start_xmit()`. It selects the TX ring from SKB queue mapping, checks available descriptors, encodes checksum/VLAN/TSO metadata, DMA maps the linear head and fragments, fills TX descriptors, uses a write barrier before updating host mailbox producer indices, accounts queue bytes, and stops/wakes queues based on descriptor pressure. Completion is handled by `bnx2_tx_int()`, which reads the hardware TX consumer, waits for full GSO completion when needed, unmaps DMA, frees SKBs, updates queue accounting, stores consumer indices, and uses a memory barrier before waking stopped queues.

RX completion is handled by `bnx2_rx_int()`. It reads the hardware RX consumer, uses read barriers around status-block and descriptor consumption, syncs DMA for CPU, interprets `l2_fhdr` status/length/VLAN/hash/checksum information, drops errored frames, either copies small packets or builds SKBs from the DMA buffer/page frags, recycles buffers on allocation failures, validates MTU, records RX queue, passes packets to GRO, then updates RX producer indices and byte sequence registers.

Interrupt flow depends on mode. INTx uses `bnx2_interrupt()` with shared-IRQ filtering and explicit ACK masking; MSI uses `bnx2_msi()`; one-shot MSI/MSI-X uses `bnx2_msi_1shot()`. All schedule NAPI unless interrupts are suppressed by `intr_sem`. `bnx2_poll()` handles link attention, TX/RX work, optional CNIC polling, and interrupt re-enable for vector 0. `bnx2_poll_msix()` handles fast TX/RX work for additional MSI-X vectors.

Link management is centered on `bnx2_init_phy()`, `bnx2_setup_phy()`, and `bnx2_set_link()`. The driver has separate copper, 5706 SerDes, 5708 SerDes, 5709 SerDes, remote-phy, 2.5G, forced-link, flow-control, and parallel-detect paths. Link changes can arrive via attention bits, remote firmware events, timer polling, or ethtool-triggered reconfiguration, and ultimately update MAC mode, pause state, RX contexts, netif carrier, and firmware link status.

Close and teardown run the inverse sequence. `bnx2_close()` disables/synchronizes interrupts, disables NAPI/TX, deletes the timer, tells firmware to unload or suspend, frees IRQs/SKBs/DMA memory/NAPI, and clears carrier. `bnx2_remove_one()` unregisters the netdev, deletes timer/work, unmaps MMIO, frees stats/temp blocks, releases firmware, frees netdev, and releases PCI resources.

## Dependencies

- Linux kernel subsystems: PCI, netdevice, NAPI, ethtool, MII/PHY ioctl, DMA mapping, interrupts, timers, workqueues, firmware loader, power management, PCI AER/error recovery, VLAN, GRO, SKB/page allocation, CRC32, and netpoll when configured.
- Local driver headers: `bnx2.h` supplies register addresses, descriptor layouts, private state, flags, constants, and access macros; `bnx2_fw.h` supplies firmware file formats and CPU register descriptors; `cnic_if.h` supplies the optional CNIC interface.
- External firmware files: `bnx2/bnx2-mips-06-6.2.3.fw`, `bnx2/bnx2-rv2p-06-6.0.15.fw`, `bnx2/bnx2-mips-09-6.2.1b.fw`, `bnx2/bnx2-rv2p-09ax-6.0.17.fw`, and `bnx2/bnx2-rv2p-09-6.0.17.fw`.
- Hardware/firmware contracts: shared memory mailboxes, MCP firmware acks, status/statistics block layouts, PHY register conventions, NVRAM command protocol, context memory layout, and chip-specific errata.

## Integration Points

- PCI core calls `probe`, `remove`, `shutdown`, PM callbacks, and PCI error handlers through `bnx2_pci_driver`.
- Networking core calls netdev operations for open/stop, transmit, multicast/unicast filtering, stats, MTU, MAC address, feature changes, MII ioctl, TX timeout, and optional polling controller.
- NAPI and IRQ core drive `bnx2_poll()` and `bnx2_poll_msix()` after ISR scheduling.
- Ethtool reaches diagnostics and configuration through `bnx2_ethtool_ops`, including disruptive offline tests that reset the chip.
- Firmware loader supplies runtime firmware blobs; firmware mailboxes provide reset, link, suspend, keep-VLAN, and heartbeat coordination.
- CNIC, when enabled, probes through `bp->cnic_probe` and receives callbacks/control hooks for iSCSI/offload coexistence.
- Power management and WOL paths integrate with PCI power states and device wakeup flags.

## Risks

- DMA and ring lifetime are delicate: every TX/RX buffer must be unmapped exactly once across normal completion, allocation failure, reset, close, suspend, and error recovery paths.
- Ordering requirements are explicit: TX descriptor writes rely on `wmb()`, status-block consumption uses `rmb()`, TX queue wakeup relies on `smp_mb()`, and many MMIO writes are flushed with reads.
- Firmware mailbox synchronization can time out or return error; reset and suspend behavior depends on firmware state, shared-memory signatures, and chip generation.
- Link setup has many chip/media special cases. SerDes, remote PHY, 2.5G, parallel detection, forced link-down, and flow-control negotiation can regress independently.
- Interrupt mode transitions are complex. MSI can be disabled globally, automatically disabled for specific AMD bridge/5706 combinations, tested after open, and replaced with INTx on failure.
- NVRAM writes perform alignment repair, page buffering, erase/write-enable sequencing, and locking. Early returns in lower read/write paths must preserve hardware lock/access invariants.
- Ettool ring/channel/coalescing changes reset live hardware and must keep NAPI, IRQ, CNIC status-block info, stats preservation, and queue counts consistent.
- Power management and PCI error recovery share reset/start/stop helpers; incorrect sequencing can leave NAPI enabled without IRQs, DMA active across D3/reset, or firmware in an unexpected state.
- Some hardware errata are encoded as chip revision checks. Changes to feature flags or initialization order can re-expose known broken jumbo, statistics, CRC, WOL, MSI, or SerDes behaviors.

## Test and Build Signals

- Build coverage comes from compiling this driver with the relevant kernel config options: `CONFIG_BNX2` or equivalent driver selection, `CONFIG_CNIC` for CNIC paths, `CONFIG_PM_SLEEP` for suspend/resume, and `CONFIG_NET_POLL_CONTROLLER` for netpoll.
- Firmware availability is a runtime signal: `bnx2_open()` fails if the selected MIPS/RV2P firmware cannot be loaded or fails format validation.
- Registration/runtime signals include successful `register_netdev()`, probe log output, open-time `using MSI` or `using MSIX` messages, and absence of firmware sync timeout logs.
- Built-in ethtool diagnostics provide online/offline validation through register, memory, loopback, NVRAM CRC, interrupt, and link tests.
- Datapath signals include TX timeout dumps, queue accounting consistency, RX/TX packet counters from `bnx2_get_stats64()` and ethtool stats, GRO receive operation, VLAN tag handling, checksum offload behavior, RSS/TSS queue distribution, and stable operation across MTU/ring/channel/coalescing changes.
- Recovery signals include successful MSI fallback to INTx when the interrupt test fails, clean close/open cycles, suspend/resume with WOL settings, shutdown to D3hot on poweroff, and PCI error recovery returning `PCI_ERS_RESULT_RECOVERED` after slot reset.
