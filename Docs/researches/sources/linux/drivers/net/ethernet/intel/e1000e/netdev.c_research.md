# Research: sources/linux/drivers/net/ethernet/intel/e1000e/netdev.c

## Purpose

`netdev.c` is the main Linux network-driver body for Intel e1000e PCI Ethernet adapters. It binds PCI device IDs to per-MAC capability tables, allocates and registers the `net_device`, manages open/close/reset/suspend/resume flows, configures descriptor rings and interrupts, and implements the transmit, receive, NAPI, VLAN, timestamping, Wake-on-LAN, and error-recovery paths.

The file is the integration layer between the Linux PCI/netdev/PM/PTP APIs and the hardware-specific MAC, PHY, and NVM operation tables supplied through `struct e1000_info`.

## Important APIs/Data Structures

- `e1000e_driver_name`, `e1000_info_tbl[]`, `e1000_pci_tbl[]`, and `e1000_driver` define the module identity, board-family dispatch table, PCI IDs, and `struct pci_driver` registration.
- `e1000e_netdev_ops` wires Linux netdev callbacks to driver entry points: `e1000e_open`, `e1000e_close`, `e1000_xmit_frame`, `e1000e_get_stats64`, `e1000e_set_rx_mode`, `e1000_set_mac`, `e1000_change_mtu`, `e1000_ioctl`, VLAN add/kill, feature changes, and hardware timestamp get/set.
- `struct e1000_adapter` is the central driver-private state accessed via `netdev_priv()`. This file uses its rings, flags, timers, work items, interrupt mode, PM state, stats, PTP timecounter, hardware timestamp state, WoL settings, and `struct e1000_hw`.
- `struct e1000_hw` carries hardware register base addresses and nested MAC/PHY/NVM operation tables. Calls such as `hw->mac.ops.reset_hw`, `init_hw`, `setup_link`, `rar_set`, `update_mc_addr_list`, and `hw->phy.ops.*` abstract chipset-specific behavior.
- `struct e1000_ring` models one Tx or Rx descriptor ring, including DMA descriptor memory, software buffer metadata, producer/consumer indexes, head/tail MMIO pointers, interrupt moderation values, and ring name.
- `struct e1000_buffer` and `struct e1000_ps_page` track SKBs, mapped DMA addresses, page-backed buffers, timestamps, packet counts, and descriptor ownership metadata.
- Register access is through `er32`, `ew32`, `__er32`, `__ew32`, and direct `readl`/`writel` to ring tail/head pointers. `__ew32_prepare()` applies a manageability-engine arbitration workaround before selected writes.

## Control Flow

Module load calls `e1000_init_module()`, which registers `e1000_driver` with PCI. On a matching device, `e1000_probe()` disables selected ASPM states, enables PCI memory access, configures DMA, claims BARs, allocates `net_device` plus `struct e1000_adapter`, maps MMIO and optional flash, installs netdev and ethtool ops, initializes NAPI, checks module options, allocates ring structs, copies hardware operation tables, probes board variants, validates NVM checksum, reads the MAC address, initializes timers/work items/PTP/WoL, resets hardware, gets firmware ownership when appropriate, and registers the netdev.

Opening the interface through `e1000e_open()` blocks test mode, resumes runtime PM, allocates Tx and Rx descriptor resources, coordinates AMT ownership, powers up the PHY, configures manageability VLAN state, configures Rx/Tx hardware before interrupts are requested, requests MSI-X/MSI/legacy IRQs, tests MSI when used, enables NAPI and interrupts, marks the adapter up, and triggers a link-status interrupt to start link handling.

Closing through `e1000e_close()` waits for reset activity, resumes runtime PM, calls `e1000e_down()` and frees IRQs when the device is present, detaches NAPI from queues, disables NAPI, frees rings, removes manageability VLAN state, releases AMT/firmware ownership when needed, removes latency QoS, and returns the device to runtime PM.

The Tx path starts at `e1000_xmit_frame()`. It rejects packets while down, pads very small frames, handles TSO header workarounds, computes needed descriptors, optionally transfers DHCP manageability data to firmware, stops the queue if the ring is short, prepares VLAN/TSO/checksum/no-FCS/timestamp flags, DMA maps linear and fragmented SKB data with `e1000_tx_map()`, fills descriptors with `e1000_tx_queue()`, records byte/packet accounting, and writes the tail unless batching allows deferral.

The Rx path is interrupt/NAPI driven. IRQ handlers read `ICR`, handle link-status changes, schedule watchdog/reset work for errata or ECC errors, and schedule NAPI. `e1000e_poll()` cleans Tx completions and dispatches to the selected Rx cleaner. `e1000_clean_rx_irq()`, `e1000_clean_rx_irq_ps()`, and `e1000_clean_jumbo_rx_irq()` handle normal, packet-split, and jumbo receive formats. They unmap DMA, discard malformed multi-descriptor frames when unsupported, adjust CRC/FCS policy, apply copybreak, checksum/RSS/timestamp metadata, pass packets to GRO via `e1000_receive_skb()`, and replenish descriptors through the active allocation callback.

Reset and reconfiguration pivot through `e1000e_reset()`, `e1000_configure()`, and `e1000e_up()`. Reset recalculates packet-buffer allocation and flow-control watermarks, handles adaptive interrupt moderation constraints, flushes i219 descriptor rings before reset, calls MAC reset/init operations, restores manageability VLAN and timestamp state, configures EEE advertisement, and powers down the PHY when inactive. Configuration programs Rx mode, VLAN state, manageability pass-through, Tx registers, RSS hash registers, RCTL/RFCTL/PSRCTL, Rx descriptor base/length/head/tail, checksum offload, interrupt moderation, and initial Rx buffers.

The watchdog path (`e1000_watchdog()` and `e1000_watchdog_task()`) runs outside interrupt context. It detects link transitions, updates carrier and queue state, applies link-up PHY/MAC workarounds, updates statistics and adaptive interrupt settings, schedules resets for ring/packet-buffer conditions, detects Tx hangs, restores locally administered addresses after reset-prone parts, and clears stuck Rx hardware timestamps.

Power management and error recovery are handled by `e1000e_pm_freeze()`, `__e1000_shutdown()`, `__e1000_resume()`, runtime PM callbacks, S0ix entry/exit flows, `e1000_shutdown()`, and PCI ERS callbacks. These flows quiesce netdev state, release/request interrupts, configure WoL or PHY wake, power down PHY/MAC as allowed, apply platform workarounds, restore hardware, and reattach the netdev.

## Dependencies

- Linux subsystems: PCI, netdevice, NAPI, DMA mapping, interrupt APIs, VLAN, ethtool integration, runtime/system PM, CPU latency QoS, PTP/timecounter, sk_buff/GRO, MII ioctls, PCI error recovery, and optional netpoll.
- Local headers: `e1000.h` supplies register definitions, flags, structures, helper macros, board IDs, hardware operation prototypes, and wrappers such as `er32`, `ew32`, `e1e_rphy`, and `e1000_read_nvm`; `e1000e_trace.h` supplies tracepoints.
- Hardware-family operation tables: `e1000_82571_info`, `e1000_ich8_info`, `e1000_pch_*_info`, and similar entries supply MAC/PHY/NVM ops and capability flags used by probe and runtime paths.
- NVM helpers are used for checksum validation, MAC address loading, EEPROM version, WoL settings, and PBA strings.

## Integration Points

- PCI core enters through `e1000_probe()`, `e1000_remove()`, `e1000_shutdown()`, and PCI ERS handlers.
- Net core enters through `e1000e_netdev_ops`, NAPI polling, carrier changes, queue stop/wake calls, and feature negotiation.
- Interrupt core uses MSI-X with separate Rx/Tx/other vectors when available, otherwise MSI or shared legacy IRQ. The code includes fallback and MSI self-test paths.
- Runtime and system PM use `dev_pm_ops` plus `pm_runtime_*`, `pm_schedule_suspend()`, Wake-on-LAN setup, PHY wake registers, and S0ix-specific register sequences.
- PTP/hardware timestamp integration uses hwtstamp netdev ops, SYSTIM/TIMINCA registers, `timecounter`, Tx timestamp work, and Rx timestamp descriptor/status checks.
- Firmware/manageability integration uses DRV_LOAD ownership bits, AMT special handling, management VLANs, DHCP data transfer, SMBus/ME arbitration workarounds, and S0ix ME handoff registers.

## Risks

- Descriptor ring correctness is sensitive to DMA barriers, index wrapping, and hardware tail updates. Missed barriers or incorrect cleanup can cause DMA corruption, queue stalls, or packet loss.
- Reset, PM, watchdog, interrupt, and netdev state transitions share hardware and ring state. Ordering bugs around `__E1000_DOWN`, `__E1000_RESETTING`, NAPI, IRQ masking, and runtime PM can produce races.
- Hardware-family errata are deeply interleaved with generic flows. Removing or moving conditional workarounds for TARC, RCTL/RXDCTL/TXDCTL, ASPM, S0ix, descriptor flushing, ME arbitration, or CRC stripping can regress specific devices.
- Timestamping supports only one outstanding Tx timestamp SKB and relies on workqueue polling; failure to clear `tx_hwtstamp_skb` or stale valid bits can leak SKBs or block future timestamps.
- MTU, CRC stripping, packet split, jumbo frames, and RXFCS/RXALL features interact. Invalid combinations are rejected in some paths, but feature or MTU changes must still reinitialize hardware consistently.
- Interrupt moderation values are represented differently in user-facing interrupts/sec and hardware EITR/ITR units. Incorrect conversion can create excessive interrupt rates or high latency.

## Test/Build Signals

- Build signals: compile the e1000e driver with `CONFIG_E1000E`, `CONFIG_PCI_MSI`, `CONFIG_PM`, `CONFIG_PTP_1588_CLOCK`, and optional `CONFIG_NET_POLL_CONTROLLER` combinations to cover conditional code paths.
- Probe/remove smoke tests should show PCI registration, valid NVM checksum, valid MAC address, netdev registration, and clean resource unwinding on injected failures.
- Runtime tests should cover `ip link set up/down`, traffic Tx/Rx under normal MTU and jumbo MTU, VLAN filtering/stripping, multicast/promiscuous modes, checksum offload, TSO/TSO6, RXHASH, RXFCS/RXALL feature toggles, and queue recovery after Tx timeout.
- Interrupt tests should exercise MSI-X, MSI, and legacy fallback where hardware and kernel support allow, including the MSI self-test path.
- PM tests should cover runtime suspend/resume, system suspend/resume, Wake-on-LAN, link-change wake, and S0ix-capable platforms.
- Timestamp tests should use hwtstamp/PTP tools to verify supported Rx filters, single outstanding Tx timestamp behavior, and timestamp recovery across reset.
