# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_main.c

## Purpose

`igc_main.c` is the central Linux network driver implementation for Intel I225/I226-family 2.5G Ethernet controllers. It registers the PCI driver and netdevice, manages adapter lifecycle, configures Tx/Rx descriptor rings, handles interrupts and NAPI polling, implements skb/XDP/AF_XDP datapaths, tracks statistics, manages filters, and exposes traffic-control, PTP timestamping, TSN, power-management, and PCI error-recovery integration.

## Important APIs/data structures

- `struct igc_adapter` is the main private device state. This file uses it for PCI/netdev ownership, queue counts, rings, q_vectors, PTP/TSN/FPE state, feature flags, timers, work items, statistics, and hardware state.
- `struct igc_hw` is the hardware abstraction inside the adapter and provides MAC/PHY/NVM operation tables and MMIO address state.
- `struct igc_ring` represents one Tx or Rx descriptor ring, with descriptor memory, DMA address, buffer metadata, queue index, hardware register index, XDP/XSK pool state, and TSN queue controls.
- `struct igc_q_vector` ties one NAPI instance and interrupt vector to up to one Rx ring and one Tx ring.
- `struct igc_tx_buffer` and `struct igc_rx_buffer` track software ownership of DMA mappings, pages, skbs, XDP frames, and AF_XDP buffers.
- `igc_netdev_ops` wires Linux netdevice entry points: open, stop, transmit, receive-mode changes, MAC change, MTU, timeout, stats, feature changes, TC setup, BPF/XDP setup, XDP transmit, XSK wakeup, timestamp access, and hardware timestamp get/set.
- `igc_driver` wires PCI callbacks: probe, remove, PM, shutdown, and PCI error handlers.

## Control flow

Probe starts in `igc_probe()`: enable PCI memory access, configure DMA, request BARs, enable PTM if available, allocate a multiqueue netdevice, map MMIO, install `netdev_ops`, ethtool, XDP metadata ops, XSK metadata ops, copy MAC/PHY operation tables from `igc_info_tbl`, get hardware invariants, set feature flags, initialize software state and interrupt queues, reset hardware, validate/read NVM and MAC address, initialize timers/work/PTP/TSN/FPE, reset again, take hardware control, and register the netdevice. Failure paths unwind hardware control, PTP, interrupt vectors, MMIO, netdev, PCI regions, and PCI enablement.

Opening the interface flows through `igc_open()` and `__igc_open()`: set real queue counts, runtime-resume the PCI device, allocate all Tx/Rx descriptor resources, power up and configure link, configure hardware rings and filters, request IRQs, enable NAPI, clear pending interrupts, enable interrupts, start netdev Tx queues, and schedule the watchdog. Closing through `igc_close()` and `__igc_close()` calls `igc_down()`, releases hardware control, frees IRQs, and frees descriptor resources. `igc_down()` stops carrier and queues, disables hardware Rx/Tx and interrupts, disables NAPI, deletes timers, snapshots stats, resets hardware, disables rings, cleans buffers, and stops FPE verification when active.

Transmit starts at `igc_xmit_frame()`, pads too-small skbs, selects a ring by `skb->queue_mapping`, and calls `igc_xmit_frame_ring()`. The ring path reserves descriptors, computes TSN launch time if enabled, optionally inserts an empty frame for Qbv cycle handling, rejects packets during Qbv transition or gate closure, enforces `max_sdu`, handles hardware timestamp requests, captures VLAN flags, pads preemptible short frames, emits TSO or checksum context descriptors, maps skb fragments to DMA descriptors, and updates the hardware tail. Completion is reclaimed by `igc_clean_tx_irq()` from NAPI, which checks descriptor done bits, handles FPE verification markers, holds AF_XDP completions with pending timestamps, frees skbs/XDP frames or reports XSK completions, updates BQL/statistics, wakes stopped subqueues, and detects Tx hangs.

Receive is driven by `igc_poll()`, which calls `igc_clean_rx_irq()` for page-backed rings or `igc_clean_rx_irq_zc()` for AF_XDP zero-copy rings. The page-backed path checks descriptor length, honors DMA barriers, gets and syncs the page buffer, handles inline Rx timestamps, optionally lets FPE consume verification packets, runs XDP when there is no in-progress skb, converts pass packets into skbs via build/construct helpers, reuses or frees pages, handles multi-descriptor frames, validates/pads headers, fills hash/checksum/VLAN/protocol fields, and submits packets through GRO. The zero-copy path uses XSK buffers, invokes XDP directly, dispatches pass packets to skb construction, frees or redirects buffers, refills the ring, and manages need-wakeup state.

Interrupt setup prefers MSI-X through `igc_set_interrupt_capability()`, `igc_alloc_q_vectors()`, and `igc_request_msix()`, falling back to MSI and then legacy shared IRQs. MSI-X uses one "other" vector for link/reset/timestamp causes and queue vectors for NAPI. Interrupt handlers write deferred ITR values, schedule NAPI, schedule reset work, update link-watchdog timers, and process PTP timestamp events.

Watchdog flow runs from timer to work item. `igc_watchdog_task()` checks link, reports link up/down, adjusts EEE and Tx timeout behavior, updates TSN launch-time offsets, waits for 1000Base-T remote receiver status when needed, updates stats, marks Tx rings for hang detection, kicks Rx cleanup after allocation failure, checks PTP Tx hangs, and reschedules itself while the adapter is up.

Traffic-control flow enters through `igc_setup_tc()`. TAPRIO/Qbv validation and saving configures gate schedules, queue open windows, max SDU, preemption state, and Qbv transition state. ETF controls launch-time enablement per queue. CBS validates queue ordering and stores shaper parameters for the top service queues. MQPRIO enforces one queue per traffic class and priority-ordered TC-to-queue mapping before applying TSN offload.

## Dependencies

- Linux networking and PCI APIs: netdevice, NAPI, DMA mapping, skbuff, VLAN, XDP, AF_XDP, BPF, traffic control, PTP, runtime PM, PCI error recovery, MSI/MSI-X, timers, workqueues, hrtimers, and ethtool FPE/MMSV helpers.
- Driver headers: `igc.h`, `igc_hw.h`, `igc_tsn.h`, and `igc_xdp.h`.
- Cross-file igc helpers not implemented here include MAC/PHY hardware operations, NVM/MAC invariant setup, ethtool operations, PTP helpers, TSN offload application, XDP program/pool setup, FPE helpers, LED setup/free, register dump helpers, and hardware constants.
- MMIO access is centralized by `igc_rd32()` plus write macros; `igc_rd32()` detects all-ones reads and detaches the netdevice on apparent PCIe link loss.

## Integration points

- The Linux PCI core enters through `igc_driver`; the Linux net stack enters through `igc_netdev_ops`.
- `igc_probe()` integrates with NVM helpers by validating checksum and reading the MAC address after reset.
- PHY helpers are used through `igc_power_up_link()`, reset/down paths, and link watchdog operations.
- PTP integration appears in reset, suspend, timestamp interrupt handling, Tx timestamp requests, Rx timestamp metadata, XDP metadata, and hardware timestamp netdev ops.
- XDP/AF_XDP integration spans BPF setup, Rx execution, XDP Tx, XSK wakeup, zero-copy Rx/Tx, and XSK Tx metadata for timestamps and launch time.
- TSN integration spans netdev traffic-control callbacks, descriptor launch-time context descriptors, Qbv hrtimer gate updates, CBS/MQPRIO/TAPRIO state saving, and `igc_tsn_offload_apply()`.
- NFC/filter integration manages MAC filters, VLAN priority filters, ethertype filters, flex filters, default queue selection, and restoration after reset.
- Power management uses `__igc_shutdown()`, runtime suspend/resume, wake filters, wake packet delivery, PHY power control, and runtime-idle link checks.

## Risks

- Ring lifecycle is highly stateful: descriptor memory, buffer metadata, NAPI registration, XDP memory models, XSK pools, hardware queue enables, and interrupt vectors must stay synchronized during open, close, reinit, XDP pool changes, PM, and error recovery.
- Tx timestamp registers are scarce; skipped hardware timestamps are counted, and AF_XDP completions can be held while a timestamp is pending.
- Qbv launch-time handling mutates queue gate state and may drop or delay traffic during transitions, closed gates, max-SDU violations, or failed empty-frame insertion.
- XDP and jumbo frames are restricted together; `igc_change_mtu()` rejects jumbo MTUs while XDP is enabled.
- MMIO all-ones reads trigger device detach; code paths must tolerate `hw->hw_addr` becoming removed.
- MSI-X setup fallback frees and reallocates queue resources; failure handling must preserve consistent queue state.
- Flex filter programming has strict 8-byte length alignment and limited slots; restore order and deletion behavior matter because disabled filter table contents are left intact.
- Runtime PM and wake-on-LAN paths reconfigure receive filters and PHY power, so regressions can affect wake behavior or link after resume.

## Test/build signals

- Build coverage should include `CONFIG_IGC`, XDP/AF_XDP, PTP, traffic-control offloads, and optional LED paths when enabled.
- Probe smoke tests should show successful PCI enablement, MAC address logging, netdevice registration, and absence of NVM checksum or invalid MAC errors.
- Interface up/down tests exercise descriptor allocation/free, IRQ request/free, NAPI enable/disable, link power, and watchdog scheduling.
- Datapath tests should include normal TCP/UDP traffic, checksum offloads, TSO/TSO6, VLAN Rx/Tx, RSS hash reporting, multicast/promiscuous mode, MTU changes, and Tx timeout recovery.
- XDP tests should cover attach/detach, XDP_PASS/DROP/TX/REDIRECT, XDP metadata hash/timestamp, XDP xmit, and AF_XDP zero-copy Rx/Tx with need-wakeup behavior.
- TSN tests should cover TAPRIO schedule validation, ETF launch time, CBS ordering constraints, MQPRIO queue mapping, max SDU enforcement, and Qbv gate transitions.
- PM/error tests should cover suspend/resume, runtime suspend/resume, wake-on-LAN packet delivery, shutdown wake settings, PCI AER slot reset, and device removal while down/up.
