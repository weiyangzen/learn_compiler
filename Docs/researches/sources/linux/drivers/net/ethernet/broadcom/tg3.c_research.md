# Research: sources/linux/drivers/net/ethernet/broadcom/tg3.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f6727f67d8f7_0001: lines 1-10168
- chunk_d245cc8654af_0002: lines 10169-18436

## Synthesized Findings

### chunk_f6727f67d8f7_0001 lines 1-10168

# Chunk Research: chunk_f6727f67d8f7_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/tg3.c`
Line range: 1-10168

## Scope

This chunk is the opening and main foundational body of the Broadcom Tigon3 Ethernet driver. It starts with includes, module metadata, constants, PCI ID tables, ethtool statistic/test string tables, and low-level register access helpers. It then defines most of the driver's core mechanics: APE/ASF management firmware coordination, interrupt control, MDIO/PHY access, copper and fiber link setup, power and NVRAM handling, firmware loading, PTP clock helpers, NAPI polling, TX/RX datapaths, ring allocation, reset/halt logic, multicast/RSS helpers, and the beginning of hardware reinitialization.

The requested range ends inside `tg3_reset_hw()` immediately after the Dell 5762 maximum-read-request-size workaround. The remainder of `tg3_reset_hw()` and all later open/close, ethtool, probe, suspend/resume, and PCI driver registration code are outside this chunk.

## APIs And Data Defined

- Driver identity and module data:
  - `DRV_MODULE_NAME`, `TG3_MAJ_NUM`, `TG3_MIN_NUM`, reset-kind constants, default message mask, MTU/ring/DMA size constants, firmware names, module author/description/license/firmware declarations, and `tg3_debug`.
  - `tg3_pci_tbl[]` enumerates supported Broadcom/Altima/SysKonnect/Apple/Fujitsu PCI device IDs plus `driver_data` flags for 10/100-only and 5705 10/100 variants.
  - `ethtool_stats_keys[]` and `ethtool_test_keys[]` define exported statistic and self-test labels used later by ethtool operations.
- Flag and register access API:
  - `_tg3_flag()`, `_tg3_flag_set()`, `_tg3_flag_clear()` and the `tg3_flag*` macros wrap `TG3_FLAG_*` bit operations on `tp->tg3_flags`.
  - `tg3_write32()`, `tg3_read32()`, APE read/write helpers, indirect register helpers, mailbox helpers, `tw32*`/`tr32*` macros, and `tg3_write_mem()`/`tg3_read_mem()` abstract normal MMIO, config-space indirect access, mailbox access, and NIC SRAM windows.
  - Several write paths encode hardware workarounds: posted-write flushing, 5906 mailbox offsets, duplicate TX mailbox writes, indirect mailbox special cases, SRAM access through PCI config space, and avoiding unsupported 5906 SRAM regions.
- APE/ASF and firmware coordination:
  - `tg3_ape_lock_init()`, `tg3_ape_lock()`, `tg3_ape_unlock()`, `tg3_ape_event_lock()`, `tg3_ape_send_event()`, `tg3_ape_driver_state_change()`, and `tg3_send_ape_heartbeat()` coordinate with the Application Processing Engine.
  - Under `CONFIG_TIGON3_HWMON`, `tg3_ape_wait_for_event()` and `tg3_ape_scratchpad_read()` provide scratchpad message reads through APE shared memory.
  - `tg3_generate_fw_event()`, `tg3_wait_for_event_ack()`, `tg3_ump_link_report()`, `tg3_stop_fw()`, and the `tg3_write_sig_*()` helpers implement legacy firmware/ASF mailbox handshakes.
- Interrupt and NAPI APIs:
  - `tg3_disable_ints()`, `tg3_enable_ints()`, `tg3_has_work()`, `tg3_int_reenable()`, `tg3_irq_sync()`, `tg3_irq_quiesce()`, `tg3_full_lock()`, and `tg3_full_unlock()` manage interrupt masking, status tags, and lock/IRQ synchronization.
  - ISR entry points in this range include `tg3_msi_1shot()`, `tg3_msi()`, `tg3_interrupt()`, `tg3_interrupt_tagged()`, `tg3_test_isr()`, and optional `tg3_poll_controller()`.
  - NAPI lifecycle and poll helpers include `tg3_poll()`, `tg3_poll_msix()`, `tg3_poll_work()`, `tg3_napi_init()`, `tg3_napi_enable()`, `tg3_napi_disable()`, `tg3_napi_fini()`, `tg3_netif_stop()`, and `tg3_netif_start()`.
- MDIO, PHY, link, and EEE APIs:
  - `__tg3_readphy()`, `tg3_readphy()`, `__tg3_writephy()`, `tg3_writephy()`, Clause 45 accessors, DSP/shadow/aux-control helpers, `tg3_bmcr_reset()`, and the phylib `tg3_mdio_read()`/`tg3_mdio_write()` callbacks form the PHY register access layer.
  - `tg3_mdio_init()`, `tg3_mdio_start()`, `tg3_mdio_fini()`, `tg3_phy_init()`, `tg3_phy_start()`, `tg3_phy_stop()`, and `tg3_phy_fini()` allocate/register the MDIO bus and attach/detach phylib devices.
  - Copper setup is handled by `tg3_setup_copper_phy()` plus helpers for autonegotiation, flow control, advertised capability pull/push, link-change reporting, APD, auto-MDIX, wirespeed, OTP PHY tuning, and chip-specific reset workarounds.
  - Fiber/SerDes setup is handled by `struct tg3_fiber_aneginfo`, `tg3_fiber_aneg_smachine()`, `fiber_autoneg()`, `tg3_setup_fiber_hw_autoneg()`, `tg3_setup_fiber_by_hand()`, `tg3_setup_fiber_phy()`, `tg3_setup_fiber_mii_phy()`, and `tg3_serdes_parallel_detect()`.
  - EEE support appears through `tg3_eee_pull_config()`, `tg3_phy_eee_adjust()`, `tg3_phy_eee_enable()`, `tg3_phy_eee_config_ok()`, and `tg3_setup_eee()`.
- Power, NVRAM, and firmware loading APIs:
  - Power helpers include `tg3_switch_clocks()`, `tg3_power_up()`, `tg3_power_down_prepare()`, `tg3_power_down()`, Vmain/Vaux GPIO switching helpers, auxiliary power coordination, and PHY power-down routines.
  - NVRAM helpers include `tg3_nvram_lock()`, `tg3_nvram_unlock()`, access-enable/disable helpers, EEPROM fallback read/write, command execution, logical/physical address translation, dword read, big-endian read, and buffered/unbuffered block write paths.
  - Firmware helpers include CPU pause/resume/halt, firmware fragment-length calculation, CPU firmware loading, 5701 A0 firmware fix loading, 57766 patch loading, and TSO firmware loading.
- PTP and timestamping APIs:
  - `tg3_get_ts_info()` reports timestamp capabilities.
  - `tg3_refclk_read()`, `tg3_refclk_write()`, `tg3_ptp_adjfine()`, `tg3_ptp_adjtime()`, `tg3_ptp_gettimex()`, `tg3_ptp_settime()`, `tg3_ptp_enable()`, `tg3_hwclock_to_timestamp()`, `tg3_read_tx_tstamp()`, `tg3_ptp_ts_aux_work()`, `tg3_ptp_init()`, `tg3_ptp_resume()`, and `tg3_ptp_fini()` implement the PHC-facing timecounter and TX/RX hardware timestamp paths.
- TX/RX datapath and rings:
  - TX completion and transmit paths are `tg3_tx()`, `tg3_tx_avail()`, `tg3_tx_frag_set()`, `tg3_tx_skb_unmap()`, `tigon3_dma_hwbug_workaround()`, `tg3_tso_bug()`, `__tg3_start_xmit()`, and `tg3_start_xmit()`.
  - RX buffer management and receive path are `tg3_frag_free()`, `tg3_rx_data_free()`, `tg3_alloc_rx_data()`, `tg3_recycle_rx()`, `tg3_rx()`, `tg3_rx_prodring_xfer()`, and `tg3_poll_link()`.
  - Ring and coherent-memory management are `tg3_rx_prodring_free()`, `tg3_rx_prodring_alloc()`, `tg3_rx_prodring_fini()`, `tg3_rx_prodring_init()`, `tg3_free_rings()`, `tg3_init_rings()`, `tg3_mem_tx_acquire/release()`, `tg3_mem_rx_acquire/release()`, `tg3_alloc_consistent()`, and `tg3_free_consistent()`.
- Reset, halt, and hardware programming:
  - `tg3_stop_block()`, `tg3_abort_hw()`, PCI state save/restore helpers, clock override/restore helpers, `tg3_chip_reset()`, `tg3_halt()`, and the visible first part of `tg3_reset_hw()` define the major reset path.
  - `tg3_set_mac_addr()`, `__tg3_set_one_mac_addr()`, `__tg3_set_mac_addr()`, `tg3_set_bdinfo()`, coalescing setup, RCB setup/disable helpers, `tg3_rings_reset()`, multicast filter helpers, RX mode setup, RSS indirection helpers, loopback helpers, feature fix/set helpers, and TX timeout/error recovery are also defined here.

## Control Flow

The low-level access layer is established first and is used by nearly every later operation. The driver chooses direct MMIO, flushed MMIO, indirect register access, mailbox access, or SRAM-window access through function pointers and flags initialized outside this chunk. Most control paths write through `tw32*()` and read through `tr32()` so chip-specific access behavior is centralized.

The firmware/management flow coordinates reset and link state with APE or legacy ASF firmware. Driver state transitions write host segment signatures and driver-state registers, then send an APE event if APE is enabled. Legacy ASF paths write NIC SRAM mailboxes, generate RX CPU events, and wait for acknowledgements. Periodic paths send heartbeats after enough jiffies have elapsed.

The MDIO flow disables MAC auto-polling before PHY transactions, optionally acquires an APE PHY lock, issues a MAC MI command, polls for `MI_COM_BUSY` to clear, restores auto-polling, and releases the lock. Phylib callers enter through `tg3_mdio_read()` and `tg3_mdio_write()` under `tp->lock`. Non-phylib setup flows call the same PHY helpers directly while holding the driver lock.

The link setup flow branches by PHY type:

- Copper uses `tg3_setup_copper_phy()`: clear MAC status, optionally force/reset PHY, apply chip-specific PHY workarounds, inspect BMSR/AUX status, validate or program autonegotiation, update flow control, adjust MAC mode and LED state, handle EEE, update CLKREQ workarounds, and report carrier changes.
- Native fiber uses `tg3_setup_fiber_phy()`: set MAC TBI mode, initialize BCM8002 if needed, run either hardware or software autonegotiation, clear MAC status-change bits, set active speed/duplex, update LEDs, and report changes.
- MII SerDes uses `tg3_setup_fiber_mii_phy()`: detect SGMII on 5719/5720, otherwise configure 1000X autonegotiation or forced mode, resolve local/remote advertisements, update flow control, MAC mode, and carrier.

The interrupt flow differs by interrupt mode. ISR handlers acknowledge or mask interrupts through mailboxes, prefetch status/ring data, check `tp->irq_sync`, and schedule NAPI. `tg3_poll()` handles legacy/shared/tagged status, error detection, link polling, TX completion, RX processing, and interrupt reenable. `tg3_poll_msix()` handles per-vector work and RSS refill coordination. Both pollers schedule the reset work item if TX recovery is needed.

The RX flow reads the hardware producer index from the status block, processes RX return descriptors until budget or no work remains, maps opaque cookies back to standard or jumbo producer rings, recycles or replaces buffers, builds SKBs, handles RX hardware timestamps, checksum status, VLAN tags, length validation, and GRO delivery. Producer-ring mailboxes are updated with ordering barriers; RSS uses vector 1 as a refill worker that transfers buffers from per-RX-queue rings into the hardware producer ring.

The TX flow selects the NAPI/TX ring from the SKB queue mapping, checks descriptor budget, prepares TSO/checksum/VLAN/timestamp flags, maps the linear head and fragments, emits one or more TX descriptors, works around DMA boundary/short-DMA/40-bit/TSO hardware bugs by GSO segmentation or SKB copying, updates queue accounting, stores `tx_prod`, and later rings the TX mailbox in `tg3_start_xmit()` unless batching via `netdev_xmit_more()`.

The reset/halt flow is layered. `tg3_halt()` stops firmware, writes pre-reset signatures, aborts hardware blocks, resets the chip, restores MAC addresses, writes post-reset signatures, and snapshots stats. `tg3_chip_reset()` saves PCI state, serializes with APE/GRC and IRQ handlers, asserts core reset, restores PCI state, polls firmware, restores base MAC mode, unlocks APE, restarts MDIO, restores clocks, and reprobes ASF configuration. `tg3_reset_hw()` starts the full hardware initialization sequence: disable interrupts, stop firmware, optionally abort existing hardware, pull link/EEE configuration for link-flap avoidance, set up EEE, optionally reset PHY, run chip reset, program PCIe/chip workarounds, initialize rings, program DMA/GRC modes, enable PTP time sync, and then continues outside this chunk.

## State And Data Effects

- `struct tg3` state is heavily mutated:
  - register access function pointers and cached control values such as `misc_host_ctrl`, `grc_local_ctrl`, `grc_mode`, `pci_clock_ctrl`, `dma_rwctrl`, `mi_mode`, `mac_mode`, `rx_mode`, `tx_mode`, and `coal_now`;
  - flags in `tp->tg3_flags` and `tp->phy_flags`;
  - link configuration and active link state in `tp->link_config`, `tp->link_up`, `tp->old_link`, `tp->serdes_counter`, and `netif_carrier`;
  - APE/ASF state such as `ape_hb`, `ape_hb_jiffies`, `last_event_jiffies`, and driver-state SRAM/APE registers;
  - PTP state including `ptp_adjust`, `pre_tx_ts`, `tx_tstamp_skb`, and `ptp_txts_retrycnt`;
  - NAPI/ring state including `tx_prod`, `tx_cons`, RX producer/consumer indexes, status tags, `rx_refill`, dropped counters, and status-block memory;
  - NVRAM state including `nvram_lock_cnt`, address translation settings, page size, and protected/access-enable state.
- Hardware state is programmed across PCI config space, BAR MMIO registers, APE registers, NIC SRAM, mailbox windows, PHY MDIO registers, NVRAM/EEPROM command/data registers, CPU scratch memory, DMA descriptor rings, status blocks, coalescing registers, MAC address filters, RSS indirection registers, and PTP clock/watchdog registers.
- DMA state is created and destroyed through coherent allocations for TX rings, RX return rings, producer rings, status blocks, and hardware stats, and streaming mappings for TX SKB data and RX packet buffers.
- Network stack-visible state is affected through queue stop/wake operations, NAPI add/enable/disable/delete, carrier on/off, GRO receive, TX completion accounting, SKB timestamping, VLAN acceleration, multicast/unicast filter programming, loopback feature changes, and TX timeout/reset scheduling.
- Several operations explicitly depend on memory ordering:
  - status-block producer indexes are ordered before descriptor/cookie reads with `rmb()`;
  - RX buffer descriptor/data updates are ordered before producer mailboxes with `wmb()` or `smp_wmb()`;
  - TX descriptor writes are ordered before TX producer updates and mailbox writes with `wmb()`;
  - TX consumer updates are ordered before queue wake checks with `smp_mb()`;
  - reset and IRQ quiesce state is published with barriers before synchronizing interrupts.

## Dependencies

- Local header dependency: `sources/linux/drivers/net/ethernet/broadcom/tg3.h` supplies the register offsets, descriptor formats, firmware header type, `struct tg3`, `struct tg3_napi`, `TG3_FLAGS`, chip/ASIC helpers such as `tg3_asic_rev()`, and most bit definitions used here.
- Linux networking core dependencies include `net_device`, NAPI, SKBs, GRO, TX queue APIs, multicast/unicast address iteration, VLAN acceleration, checksum/GSO helpers, netpoll, ethtool link-mode conversion, and timestamping structures.
- PCI and DMA dependencies include PCI config-space helpers, PCIe capability accessors, power-state APIs, MSI/MSI-X state, DMA coherent allocation, streaming DMA map/unmap/sync calls, and PCI error-state checks.
- PHY/MDIO dependencies include `mii_bus`, `phy_device`, phylib connect/start/stop/disconnect APIs, MII/MDIO constants, Broadcom PHY IDs and flags, Clause 45 EEE registers, and ethtool EEE/link-mode helpers.
- Firmware dependencies include requested firmware blobs declared at module scope (`tigon/tg3.bin`, `tigon/tg357766.bin`, `tigon/tg3_tso.bin`, `tigon/tg3_tso5.bin`) and firmware format definitions in `struct tg3_firmware_hdr`.
- PTP dependencies include `ptp_clock_info`, PHC registration handled outside this chunk, system timestamp helpers, `diff_by_scaled_ppm()`, `skb_tstamp_tx()`, and `ptp_schedule_worker()`.
- HWMON-dependent APE scratchpad reads are compiled only with `CONFIG_TIGON3_HWMON`; the actual sysfs hwmon exposure is outside this chunk.
- Functions declared but not defined in this chunk are immediate cross-chunk dependencies: `tg3_get_nstats()`, `tg3_get_estats()`, and later callers/continuations of `tg3_reset_hw()`.

## Risks And Invariants

- Locking invariants are critical. Many functions are annotated or commented as requiring `tp->lock`; reset paths deliberately drop/reacquire that lock while synchronizing IRQs. Calling these helpers without the expected lock can race with interrupt handlers, NAPI, phylib callbacks, reset work, or TX submission.
- APE/GRC/NVRAM lock ordering is delicate. `tg3_chip_reset()` intentionally does not call a matching `tg3_nvram_unlock()` because reset clears the hardware lock and it resets `tp->nvram_lock_cnt`. Changing this sequence can leave firmware or peer functions locked out.
- Register access method selection is part of correctness. Hardware flags such as `PCIX_TARGET_HWBUG`, `ICH_WORKAROUND`, `MBOX_WRITE_REORDER`, `TXD_MBOX_HWBUG`, `SRAM_USE_CONFIG`, and 5906-specific mailbox behavior alter whether reads are used to flush posted writes or whether indirect/config-space access is required.
- PHY setup has many chip revision and PHY-ID workarounds. Simplifying conditions around 5701/5703/5704/5705, 5717/5719/5720, 5761/5762, 57765/57766/57780, 5784/5785, 5906, FET PHYs, SerDes PHYs, and BCM8002 can regress link establishment, EEE, WOL, low-power behavior, or management firmware traffic.
- RX ring ownership is asymmetric by design: host-owned producer descriptors and NIC-owned return descriptors are separate. The opaque cookie, ring masks, producer indexes, and memory barriers must remain consistent or RX can reuse active DMA buffers, leak buffers, or hand corrupted SKBs to the stack.
- TX descriptors may be split for hardware DMA limits and bug workarounds. `fragmented` markers, descriptor budget accounting, DMA unmap ordering, queue stop/wake barriers, and mailbox notification batching must stay in sync or TX completions can walk the ring incorrectly.
- Timestamping state permits only one pending TX hardware timestamp. `pre_tx_ts`, `tx_tstamp_skb`, and `ptp_txts_retrycnt` must be serialized by `tg3_full_lock()` and completion/aux-work handling to avoid leaking or double-consuming SKBs.
- Reset paths interact with PCI config state, MSI enable state, memory enable bits, APE access bits, and interrupt sharing. The `CHIP_RESETTING` flag and status-block clearing prevent IRQ handlers from touching inaccessible registers during reset.
- NVRAM writes require page alignment, write-enable/write-disable command sequences, address translation for certain Atmel devices, and endian conversions. Mistakes here can corrupt firmware/configuration storage.
- Power-down/WOL paths intentionally preserve or reduce PHY advertisements based on ASF, APE, WOL speed, link-flap avoidance, and `KEEP_LINK_ON_PWRDN`. Incorrect changes can break wake-on-LAN or management side-band traffic.
- The line range ends mid-function. Any local analysis of `tg3_reset_hw()` is incomplete after line 10168, so invariants involving later block enables, MAC/RX/TX mode programming, firmware loading, coalescing, interrupt setup, and final return paths must be verified in the next chunk.

## Unresolved Cross-Chunk References

- `tg3_reset_hw()` continues after line 10168. The next chunk must cover timer prescaler setup, buffer manager programming, RX/TX block enables, descriptor control blocks, RDMAC/WDMAC/MAC/HOSTCC setup, PHY setup call sites, firmware loading, interrupt/coalescing finalization, and the function's final error handling/return.
- `tg3_init_hw()`, `tg3_restart_hw()`, `tg3_reset_task()`, `tg3_start()`, `tg3_stop()`, `tg3_open()`, `tg3_close()`, probe/remove, suspend/resume, shutdown, and PCI error handlers are outside this chunk; they are the main callers that determine when the reset, ring, interrupt, and power helpers run.
- `tg3_get_nstats()` and `tg3_get_estats()` are forward-declared here and used by `tg3_halt()`, but their definitions and exact stats accumulation behavior are outside the chunk.
- Ettool operations, self-tests, EEPROM user APIs, coalescing setters/getters, EEE setters/getters, channel/RSS configuration APIs, and netdev ops table definitions are outside this chunk even though many helpers they call are defined here.
- Device probing and invariant discovery are outside this chunk. Values such as `tp->tg3_flags`, `tp->phy_flags`, `tp->irq_cnt`, `tp->txq_cnt`, `tp->rxq_cnt`, `tp->dma_limit`, `tp->rx_pending`, `tp->fw`, `tp->fw_len`, `tp->bufmgr_config`, and access function pointers are mostly established later.
- PTP clock registration is not visible here. This chunk defines PTP callbacks and init/fini helpers, but the code that registers `tp->ptp_clock` and enables RX/TX timestamp controls is outside the range.
- HWMON sysfs integration is outside this chunk. The APE scratchpad read helper is present, but temperature attribute creation and teardown are later.
- The final `pci_driver` structure and module entry/exit binding are outside this chunk; the complete external driver API surface cannot be confirmed from this range alone.


### chunk_d245cc8654af_0002 lines 10169-18436

# Chunk Research: chunk_d245cc8654af_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/tg3.c`  
Line range: 10169-18436

## Scope Notes

This chunk covers the back half of the Broadcom Tigon3 Ethernet driver. It starts inside `tg3_reset_hw()` after earlier reset setup has already run, then covers hardware bring-up, timers, IRQ allocation and fallback, open/close, statistics, ethtool operations, offline diagnostics, NVRAM and board probing, PHY and firmware version discovery, PCI probe/remove, suspend/resume, shutdown, PCI AER recovery, and final `pci_driver` registration.

The requested range is not self-contained. It depends on register-access wrappers, firmware/PHY helpers, transmit/receive fast paths, ring allocation helpers, interrupt handlers, PTP helpers, NVRAM primitives, APE/ASF mailbox helpers, and data structures/macros defined earlier in the file and headers. The chunk itself is the main lifecycle coordinator that turns those lower-level helpers into a usable `net_device` and recovers it after configuration changes, resets, power events, and PCI errors.

## APIs And Entry Points

Primary driver entry points and callback tables in this chunk:

- `tg3_init_one(struct pci_dev *pdev, const struct pci_device_id *ent)`: PCI probe path; allocates and initializes `net_device`/`struct tg3`, maps BARs, derives invariants, configures DMA/features/queues, obtains MAC address, validates DMA, registers netdev and PTP clock.
- `tg3_remove_one(struct pci_dev *pdev)`: PCI remove path; unregisters netdev, cancels reset work, tears down PTP/firmware/PHY/MDIO and MMIO mappings.
- `tg3_open()` / `tg3_close()`: netdev `ndo_open` and `ndo_stop`; load firmware as needed, power up/down, start/stop hardware and software resources.
- `tg3_start()` / `tg3_stop()`: shared open/close core; initializes interrupts, rings, NAPI, firmware/hardware, PHY, hwmon, timer, PTP, and TX queues, then unwinds in reverse on failure or stop.
- `tg3_reset_task()` and `tg3_restart_hw()`: asynchronous and synchronous hardware restart paths after errors, config changes, and recovery.
- `tg3_suspend()` / `tg3_resume()`, `tg3_shutdown()`: PM and shutdown callbacks.
- `tg3_io_error_detected()`, `tg3_io_slot_reset()`, `tg3_io_resume()`: PCI error recovery callbacks in `tg3_err_handler`.
- `tg3_netdev_ops`, `tg3_ethtool_ops`, `tg3_pm_ops`, `tg3_driver`: callback registration tables exposed to the networking, ethtool, PM, PCI, and AER cores.

Important internal helpers in this chunk include `tg3_init_hw`, `tg3_timer`, `tg3_ints_init`, `tg3_enable_msix`, `tg3_request_irq`, `tg3_test_msi`, `tg3_request_firmware`, `tg3_get_nstats`, `tg3_get_estats`, `tg3_get_eeprom`, `tg3_set_eeprom`, link/pause/ring/channel/RSS ethtool handlers, `tg3_self_test`, `tg3_run_loopback`, `tg3_nvram_init`, the ASIC/NVRAM-specific `tg3_get_*_nvram_info` helpers, `tg3_get_invariants`, `tg3_get_device_address`, `tg3_test_dma`, `tg3_init_bufmgr_config`, and display helpers `tg3_phy_string` and `tg3_bus_string`.

## Hardware Reset And Bring-Up Tail

Lines 10169-10855 finish `tg3_reset_hw()`. The visible part programs the timer prescaler, buffer manager pools and watermarks, RX descriptor control blocks, jumbo/standard producer indices, MAC address, MTU, TX slot timing, receive rules, DMA engines, coalescing engine, MAC mode, GPIO/local control, MSI-X message interrupt mode, TX/RX data engines, firmware patches, TSO firmware, RSS keys, RX mode, LEDs, SERDES setup, PHY setup, multicast/promiscuous receive mode, receive-rule slots, and APE heartbeat interval.

Control flow is mostly chip-revision and flag driven. Examples:

- Non-5750 chips get explicit MBUF/DMA descriptor pool SRAM programming; 5705 TSO-capable devices carve out firmware space before programming the MBUF pool.
- Jumbo BD programming is enabled only for 5719 A0 or jumbo-capable non-5780-class devices, and `JUMBO_RING_ENABLE` decides whether the jumbo ring is live or disabled.
- `rdmac_mode` and `WDMAC_MODE` are built incrementally from base error bits plus hardware workarounds for 5705, 5717, 5719/5720, 5762, 57765+, 5784/5785/57780, PCIe, TSO and IPv6 LSO.
- 5719/5720 RDMA-length probing may set `TG3_FLAG_5719_5720_RDMA_BUG`; later stats polling clears the workaround after enough packets have passed.
- Firmware load failures are fatal for 5701 A0 and TSO firmware, but 57766 EEE firmware download is best-effort.
- PHY setup is skipped when `USE_PHYLIB` is set; otherwise this path calls `tg3_setup_phy()` and clears old CRC counters for copper non-FET PHYs.

The function returns directly on hardware enable timeouts and firmware/PHY setup failures. It mutates core runtime state such as `tp->mac_mode`, `tp->tx_mode`, `tp->rx_mode`, `tp->dma_limit`, RX producer indices, `tp->grc_local_ctrl`, RSS hash key registers, coalescing registers, and APE heartbeat settings.

`tg3_init_hw()` is a small wrapper that enables register access, waits for firmware boot completion, switches clocks, clears the memory window base, and delegates to `tg3_reset_hw()`.

## Timer, Stats, And Reset Work

`TG3_STAT_ADD32` and `tg3_periodic_fetch_stats()` accumulate 32-bit hardware counters into split high/low software counters while link is up. For special 5717/5762/5719 A0/5720 A0 chips, RX discards come from `HOSTCC_FLOW_ATTN_MBUF_LWM` rather than `RCVLPC_IN_DISCARDS_CNT`. This function also clears the temporary 5719/5720 RDMA workaround once TX packet counters exceed `TG3_NUM_RDMA_CHANNELS`.

`tg3_chk_missed_msi()` detects stuck work on 5717/57765-class devices by comparing RX/TX consumer positions across timer ticks and manually invoking `tg3_msi()` if progress is absent after a grace tick.

`tg3_timer()` is the periodic driver heartbeat. It holds `tp->lock`, defers work while IRQ sync or reset task is pending, checks missed MSI, flushes posted writes for SSB cores, handles non-tagged status races, schedules reset if WDMAC is disabled, polls link state through several mechanisms, enables EEE LPI after a countdown, sends ASF firmware heartbeat commands, updates APE heartbeat, and re-arms itself. `tg3_timer_init/start/stop` derive timer cadence from tagged-status capability and wire it into the kernel timer API.

`tg3_restart_hw()` restarts hardware under locks and has unusual lock annotations because it may unlock `tp->lock` and `dev->lock` to call `dev_close()` on fatal reinit failure. `tg3_reset_task()` is the workqueue reset path; it serializes with RTNL, avoids PCI recovery or non-running devices, stops PHY/netif, applies TX mailbox recovery workarounds if requested, halts and reinitializes hardware, restarts netif/PHY on success, and clears `RESET_TASK_PENDING` carefully to avoid self-deadlock in cancel paths.

## Interrupt And Queue Setup

`tg3_request_irq()` chooses an IRQ handler and IRQ flags per vector. MSI/MSI-X use `tg3_msi()` or `tg3_msi_1shot()`, INTx uses `tg3_interrupt()` or tagged-status `tg3_interrupt_tagged()`, and multi-vector labels are derived from whether a vector has TX and/or RX resources.

`tg3_test_interrupt()` temporarily replaces the normal IRQ handler with `tg3_test_isr`, forces a host coalescing interrupt, polls mailbox/status evidence for delivery, then restores the normal IRQ handler and MSI one-shot mode. `tg3_test_msi()` wraps it with PCI SERR disabled; if MSI delivery fails with `-EIO`, it falls back to INTx, resets the chip because the bad MSI may have caused Master Abort, and continues when INTx recovery succeeds.

`tg3_enable_msix()` computes requested RX/TX queues, asks PCI for a vector range, adjusts queue counts when fewer vectors are granted, programs NAPI IRQ vectors, enables RSS for multi-vector operation, optionally enables TSS, and updates real netdev queue counts. `tg3_irq_count()` reserves vector 0 for link/other interrupts when using multiqueue MSI-X. `tg3_ints_init()` selects MSI-X, MSI, or INTx, enforcing tagged-status requirements for MSI; `tg3_ints_fini()` disables MSI/MSI-X and clears queue/RSS/TSS flags.

`tg3_start()` sequences interrupt selection before DMA/ring allocation because NAPI/ring resources depend on vector count. It allocates consistent memory, initializes/enables NAPI, requests all IRQs, performs APE init handshake and hardware reset, optionally tests MSI, starts PHY and hwmon, starts the timer, marks `INIT_COMPLETE`, enables interrupts, resumes PTP, starts TX queues, and reapplies loopback feature state. Unwind labels free IRQs, disable NAPI, free consistent memory, and disable interrupt mode.

`tg3_stop()` cancels reset work, stops queues and timer, closes hwmon, stops PHY, disables interrupts, halts hardware, frees rings, clears `INIT_COMPLETE`, frees IRQs, tears down interrupt mode/NAPI, and releases consistent memory.

## Netdev Operations And Runtime Configuration

`tg3_open()` rejects opens during PCI error recovery, lazily loads firmware named by `tp->fw_needed`, adjusts TSO or EEE capability depending on firmware availability and chip type, powers up hardware, clears interrupts/`INIT_COMPLETE`, then calls `tg3_start()`. On start failure it pushes the device back toward D3hot.

`tg3_close()` rejects closes during PCI error recovery, calls `tg3_stop()`, and when the PCI device is still present prepares low-power state and drops carrier.

`tg3_get_stats64()` returns saved stats if hardware stats are absent or init is incomplete, otherwise aggregates hardware and per-NAPI dropped counters under `tp->lock`. `tg3_set_rx_mode()` applies multicast/promiscuous filters while running. `tg3_change_mtu()` stops PHY/netif, changes MTU and jumbo/TSO flags through `tg3_set_mtu()`, halts and restarts hardware, and restarts PHY/netif on success. 57766 and 5717/5719/5720 force a PHY reset for DMA mode correctness.

`tg3_netdev_ops` binds these paths plus earlier-chunk transmit, MAC-address, feature, timeout, and optional netpoll handlers.

## EtHTool, EEPROM, RSS, Channels, EEE, And Timestamping

Statistics helpers `get_stat64()`, `tg3_calc_crc_errors()`, `tg3_get_estats()`, and `tg3_get_nstats()` convert split hardware counters into ethtool and rtnl stats. Older 5700/5701 copper devices read PHY CRC counters directly rather than using MAC FCS counters.

Register and EEPROM operations:

- `tg3_get_regs_len()` returns `TG3_REG_BLK_SIZE`; `tg3_get_regs()` dumps legacy register state unless PHY is in low power.
- `tg3_get_eeprom_len()` returns `tp->nvram_size`.
- `tg3_get_eeprom()` rejects `NO_NVRAM`, disables CPMU link-aware/idle modes if needed, overrides clocks, reads arbitrary byte ranges via 4-byte aligned `tg3_nvram_read_be32()` chunks, handles partial leading/trailing words, supports rescheduling and signal interruption, then restores clocks and CPMU state.
- `tg3_set_eeprom()` validates magic and NVRAM presence, preserves unmodified bytes for unaligned head/tail words, allocates a temporary aligned buffer only when needed, and writes through `tg3_nvram_write_block()`.

Link settings support both phylib and legacy PHY paths. `tg3_get_link_ksettings()` populates supported/advertising modes, pause advertisement, active speed/duplex, link-partner advertisement, MDIX state, PHY address, and autoneg. `tg3_set_link_ksettings()` validates requested autoneg, speed, duplex, media type, and advertisement mask, then updates `tp->link_config`, marks user configuration, warns about management link flap, and triggers PHY setup if running. `tg3_nway_reset()` restarts autoneg through phylib or direct BMCR writes.

Ring, pause, RSS, and channel ethtool handlers mutate live hardware only under the right stop/lock/restart discipline:

- `tg3_set_ringparam()` validates RX/TX bounds, stops PHY/netif if running, updates `tp->rx_pending`, `tp->rx_jumbo_pending`, and each NAPI `tx_pending`, then halts and restarts hardware.
- `tg3_set_pauseparam()` either delegates pause validation/config to phylib or updates legacy flow-control flags and restarts hardware.
- `tg3_get_rxfh()` / `tg3_set_rxfh()` expose the RSS indirection table and only support Toeplitz hash with no key changes; live updates write hardware under `tg3_full_lock()`.
- `tg3_get_channels()` / `tg3_set_channels()` expose MSI-X RX/TX queue counts; live changes stop and restart the whole device.

`tg3_hwtstamp_set()` / `tg3_hwtstamp_get()` gate hardware timestamping on `PTP_CAPABLE`, map kernel PTP filter enums to `tp->rxptpctl` register bits, update RX PTP hardware while running, and set/clear `TX_TSTAMP_EN`. `tg3_get_ts_info()` is defined earlier but referenced in `tg3_ethtool_ops`.

EEE handlers require `TG3_PHYFLG_EEE_CAP`, reject direct advertisement changes, validate the LPI timer, update `tp->eee`, mark user configuration, and while running call `tg3_setup_eee()` plus `tg3_phy_reset()`.

`tg3_ethtool_ops` exposes all of these plus self-test, string sets, physical ID LED blinking, WOL, coalescing, channel, RSS, EEE, timestamp-info, and link-ksettings callbacks.

## Diagnostics And Self-Test

`tg3_vpd_readblock()` abstracts VPD acquisition. For Broadcom NVRAM directory format it locates an `EXTVPD` directory entry or falls back to default VPD offsets, reads little-endian NVRAM bytes through big-endian read helpers to preserve byte order, and returns a kmalloc buffer. For non-Broadcom magic it delegates to PCI VPD allocation.

`tg3_test_nvram()` validates NVRAM/selfboot data. It handles classic EEPROM magic, firmware selfboot formats and revisions, hardware selfboot parity format, bootstrap/manufacturing CRCs, and VPD checksum. `NO_NVRAM` is treated as success.

`tg3_test_registers()` writes/read-checks a table of common MAC, RX, host coalescing, buffer manager, and mailbox registers with chip-family skip flags. It preserves original values and restores the failing register before returning `-EIO`.

`tg3_test_memory()` selects a chip-specific SRAM memory map and calls `tg3_do_mem_test()` with zero, all-ones, and `0xaa55a55a` patterns.

`tg3_run_loopback()` constructs a test skb, optionally with a TSO header/MSS and TSO descriptor flags, maps it for DMA, posts a TX descriptor, kicks coalescing, waits for TX/RX completion, unmaps/frees the skb, validates RX descriptor ring type, length, checksum, and payload data, and relies on later ring freeing to unmap/free RX buffers. It has special queue selection for RSS/TSS multiqueue mode.

`tg3_test_loopback()` resets hardware, reroutes RSS to queue 0 for testing, performs MAC loopback where supported, then internal PHY and optional external PHY loopback for standard, TSO, and jumbo packet sizes. It temporarily masks EEE capability and restores it at exit. `tg3_self_test()` orchestrates online NVRAM/link tests and offline register/memory/loopback/interrupt tests, including stopping/restarting the live device around destructive tests.

## NVRAM, VPD, Firmware Version, And PHY Discovery

The NVRAM helpers classify flash/EEPROM type, page size, address translation, protection, and total size across many ASIC families:

- Generic `tg3_get_eeprom_size()` sizes EEPROM by power-of-two wraparound against the magic signature.
- `tg3_get_nvram_size()` reads a size word for classic EEPROM or falls back to 512 KiB.
- `tg3_get_nvram_info()`, `tg3_get_5752_nvram_info()`, `tg3_get_5755_nvram_info()`, `tg3_get_5787_nvram_info()`, `tg3_get_5761_nvram_info()`, `tg3_get_5906_nvram_info()`, `tg3_get_57780_nvram_info()`, `tg3_get_5717_nvram_info()`, and `tg3_get_5720_nvram_info()` map strap/vendor fields to JEDEC IDs, buffered/flash flags, page sizes, NVRAM sizes, protection and address-translation flags. Unsupported strap cases set `NO_NVRAM`.
- `tg3_nvram_init()` resets EEPROM access state, enables auto-SEEPROM, acquires the NVRAM lock for modern chips, chooses the family helper, derives missing size, disables access, and unlocks.

`tg3_get_eeprom_hw_cfg()` reads bootcode-populated SRAM config. It initializes defaults for PHY ID, LED mode, EEPROM write protect, and WOL, then extracts PHY type/ID, LED wiring, ASF/APE enablement, WOL capability, capacitive coupling, SERDES pre-emphasis, APD, ASPM workaround, keep-link-on-powerdown, 1G-on-Vaux, RGMII in-band flags, and disabled 1G half advertisement. It also handles 5906 shadow config and final wakeup capability state.

OTP helpers `tg3_ape_otp_read()`, `tg3_issue_otp_command()`, and `tg3_read_otp_phycfg()` read APE/chip OTP data for 5762 firmware version and 5784 PHY config.

`tg3_phy_probe()` sets default pause behavior, derives APE PHY lock number, clears unsupported Vaux link flags when management firmware is absent, delegates to phylib when requested, otherwise reads the PHY ID unless ASF/APE arbitration makes that unsafe, falls back to EEPROM or subsystem table data, marks SERDES where needed, enables EEE defaults for eligible copper devices, initializes link config, conditionally resets/configures PHY, and applies BCM5401 DSP init.

`tg3_read_vpd()` obtains VPD, optionally prefixes firmware version with Dell vendor firmware data, stores the board part number, and falls back to PCI device based part numbers for several families. Firmware-version readers parse bootcode, selfboot, hardware selfboot, ASF management firmware, DASH/NCSI/SMASH APE firmware, and 5762 OTP suffix data. `tg3_read_fw_ver()` selects among these based on NVRAM magic and management firmware flags, with `NO_NVRAM` falling back to `"sb"` plus OTP suffix.

## Invariants And PCI Probe State

`tg3_detect_asic_rev()` derives `tp->pci_chip_rev_id`, reads alternate product-ID revision registers for newer devices, normalizes known odd revisions, and sets family flags such as `CPMU_PRESENT`, `5717_PLUS`, `57765_CLASS`, `57765_PLUS`, `5755_PLUS`, `5780_CLASS`, `5750_PLUS`, and `5705_PLUS`.

`tg3_get_invariants()` is the central probe-time hardware classifier. It:

- Disables PCI memory-write-invalidate and configures miscellaneous host control for correct byte swapping and indirect access.
- Applies chipset and chip errata flags including ICH special-cycle workaround, 5701 DMA bug, EPB/40-bit DMA bug, 5700 BX TX mailbox and PCI-X target bugs, short DMA bug, CLKREQ/L1 PLL powerdown quirks, jumbo/large producer ring capabilities, write-reorder workarounds, tagged status, ASPM, BER/jitter/ADC/5704 A0 PHY bugs, statistics workaround bits, and SSB-specific access constraints.
- Selects register access methods by assigning `tp->read32`, `write32`, mailbox accessors, and TX/RX mailbox writers, including indirect and flush-posted-write variants.
- Enables the memory arbiter, computes `tp->pci_fn`, reads EEPROM hardware config before power-source switching, disables firmware TSO when ASF is enabled, grants APE PCI state access, initializes APE locks and heartbeat interval, builds `tp->grc_local_ctrl`, switches to Vmain when appropriate, derives initial jumbo mode and WOL speed.
- Determines TSO flavor (`HW_TSO_1/2/3`, `FW_TSO`, `TSO_BUG`, `TSO_CAPABLE`) and firmware blob names, interrupt capabilities (`SUPPORT_MSI`, `SUPPORT_MSIX`, `1SHOT_MSI`, `irq_max`), RSS/TSS queue maxima and default indirection, PCIe/PCI-X mode, cacheline/latency state, DMA and coalescing defaults, MDIO/phylib setup, NVRAM initialization, VPD/firmware strings, link polling mode, RX buffer offsets, ring masks, max RX posting batch, and ASPM thresholds.
- Returns PHY/MDIO errors after still collecting VPD and firmware version; the caller treats any nonzero return from `tg3_get_invariants()` as fatal.

`tg3_get_device_address()` tries platform firmware, SSB core, SRAM MAC mailbox, NVRAM at function-dependent offsets, and MAC address registers in that order. It rejects invalid MACs and replaces the Broadcom default `00:10:18:00:00:00` via `device_get_mac_address()`.

`tg3_calc_dma_bndry()`, `tg3_do_test_dma()`, and `tg3_test_dma()` compute DMA read/write control bits, run a coherent-buffer DMA self-test for older 5700/5701 chips, tune write boundary on corruption, apply chipset wait-state workarounds, and store final `tp->dma_rwctrl`.

`tg3_init_bufmgr_config()` fills default buffer-manager watermarks by chip class. `tg3_init_coal()` initializes ethtool coalescing defaults, with tagged-status clear-tick variants and reduced 5705+ interrupt/stat settings. `tg3_phy_string()` and `tg3_bus_string()` format probe log data.

`tg3_init_one()` uses all of the above to instantiate the driver. It enables PCI and BARs, allocates `alloc_etherdev_mq`, initializes locks/work, maps BAR0 and optional BAR2 APE space, installs ops, calls `tg3_get_invariants()`, chooses DMA mask/coherent mask including 40-bit and 31-bit 57766 constraints, sets checksum/TSO/VLAN/loopback features, sets MTU bounds, obtains MAC, initializes per-NAPI mailbox registers and coalescing kick bits, halts leftover firmware/UNDI DMA if needed, runs DMA self-test, initializes coalescing/timer/PTP, registers netdev, logs device/PHY/DMA details, saves PCI state, and unwinds resources on failure.

## Power Management, Shutdown, And PCI Error Recovery

`tg3_suspend()` under RTNL cancels reset work, stops PHY/netif/timer, disables interrupts, detaches the device, halts hardware, clears `INIT_COMPLETE`, and prepares power down for running devices. `tg3_resume()` attaches the device, performs APE init state change, marks init complete, restarts hardware, restarts timer/netif, and starts PHY on success.

`tg3_shutdown()` cancels reset work, detaches and closes the netdev, powers down on system poweroff, and for selected Dell PowerEdge systems on restart disables PCIe AER reporting bits if the device cannot be or is not already D3cold/unknown, then disables the PCI device.

PCI AER recovery is three-stage:

- `tg3_io_error_detected()` cancels reset work, marks `pcierr_recovery` on frozen channels, stops PHY/netif/timer, detaches netdev, halts software state with MMIO possibly blocked, disables the PCI device for recoverable errors, and returns disconnect for permanent failures.
- `tg3_io_slot_reset()` re-enables PCI, restores state, powers up running devices, and closes the netdev on unrecovered failure.
- `tg3_io_resume()` restarts hardware, reattaches, restarts timer/netif/PHY, and clears `pcierr_recovery`.

## State Mutations

Major `struct tg3` fields changed in this chunk include:

- Runtime modes and flags: `mac_mode`, `tx_mode`, `rx_mode`, `coalesce_mode`, `grc_mode`, `misc_host_ctrl`, `grc_local_ctrl`, `dma_rwctrl`, `dma_limit`, `irq_sync`, `pcierr_recovery`, and many `tg3_flag()` bits.
- Hardware identity: `pci_chip_rev_id`, `pci_fn`, `pdev_peer`, `pcix_cap`, `msi_cap`, `pci_cacheline_sz`, `pci_lat_timer`, `phy_id`, `phy_flags`, `phy_ape_lock`, `phy_otp`, `mi_mode`.
- NVRAM/VPD/firmware: `nvram_size`, `nvram_pagesize`, `nvram_jedecnum`, `fw_needed`, `fw`, `fw_len`, `fw_ver`, `board_part_number`, `nic_sram_data_cfg`.
- Queues/rings: `irq_max`, `irq_cnt`, `rxq_max`, `txq_max`, `rxq_req`, `txq_req`, `rxq_cnt`, `txq_cnt`, RSS indirection table, ring masks, pending counts, `rx_std_max_post`, `rx_offset`, `rx_copy_thresh`, NAPI mailbox addresses, vectors, `tx_pending`, coalescing kick masks and RX/TX dropped counters.
- Power/link management: `link_config`, `eee`, `setlpicnt`, `old_link`, `link_up`, `timer_offset`, `timer_multiplier`, `timer_counter`, `asf_multiplier`, `asf_counter`, `ape_hb_interval`, `pwrmgmt_thresh`, WOL flags and device wakeup state.
- Optional subsystems: `hwmon_dev`, `ptp_clock`, `ptp_info`, `rxptpctl`, `TX_TSTAMP_EN`, MDIO/phylib state.

Hardware-visible state is extensively written through `tw32*`, PCI config writes, DMA control registers, NVRAM/OTP/APE registers, mailbox registers, RSS tables, MAC/PHY registers, and SRAM memory windows.

## Dependencies

This chunk relies on earlier-in-file helpers and external kernel APIs:

- Earlier tg3 helpers: register access (`tr32`, `tw32`, mailbox variants), APE/ASF event handling, PHY read/write/setup/reset/power helpers, ring allocation and TX/RX helpers, NAPI helpers, interrupt handlers, PTP helpers, NVRAM primitives, firmware loaders, halt/reset helpers, stats dump helpers, RX mode/MAC address helpers, feature fixup/set, and TX path.
- Kernel networking APIs: netdev registration, netdev ops, ethtool ops, phylib/MDIO, NAPI, netif queue/carrier/device state, RSS helpers, hwtstamp/PTP, hwmon, firmware loader, rtnl and netdev locks.
- PCI/PM/AER APIs: PCI enable/disable/request regions, BAR ioremap, config-space access, MSI/MSI-X, VPD, DMA masks/coherent allocation, PCIe capabilities, DMI matching, SIMPLE_DEV_PM_OPS, pci_error_handlers, and module PCI driver registration.
- Hardware contracts: many Broadcom register constants, chip revision IDs, NVRAM directory formats, SRAM mailbox layouts, descriptor formats, firmware blob headers, PHY IDs, and board-specific strap values.

## Risks And Fragile Areas

- The chunk begins mid-`tg3_reset_hw()`, so correctness depends on earlier reset stages having initialized local variables such as `tpr`, `rdmac_mode`, `limit`, `err`, and baseline hardware state.
- Locking is subtle. Restart paths deliberately drop and reacquire `tp->lock` and `dev->lock`, reset work serializes with RTNL and `RESET_TASK_PENDING`, timer callbacks can schedule reset work, and AER paths must avoid touching blocked MMIO.
- Error unwinds in `tg3_start()` and `tg3_init_one()` must match allocation order exactly: interrupt mode, IRQs, NAPI, consistent memory, BAR mappings, APE mappings, firmware, MDIO/phylib, netdev registration, and PTP are all separately owned.
- Hardware errata dominate behavior. Small changes to revision checks, flags, DMA boundary bits, mailbox accessors, coalescing mode bits, PHY reset decisions, or NVRAM strap handling can regress only one board family.
- Several code paths intentionally continue after partial failure, such as firmware fallback disabling TSO/EEE, 57766 firmware download being best-effort, and `tg3_get_invariants()` doing VPD/FW reads after PHY probe failure. These are not ordinary fatal-error patterns.
- Live ethtool changes frequently halt and restart hardware. Failure paths may leave carrier/PHY/netif state changed unless the exact restart and `tg3_phy_start()` conditions are preserved.
- Self-tests are destructive: register and memory tests write hardware registers/SRAM, loopback mutates PHY/MAC modes and RSS routing, and interrupt tests temporarily replace IRQ handlers.
- EEPROM access manipulates clocks and CPMU low-power bits and must restore them even on partial read, signal interruption, or NVRAM read failure.
- `tg3_io_error_detected()` dereferences `netdev_priv(netdev)` before checking `netdev`; if `pci_get_drvdata()` can actually be NULL in that callback, the comment's "maybe we don't have netdev yet" does not match the code shape.
- `tg3_set_channels()` ignores the return value from `tg3_start()` after a live stop, so callers always see success even if restart fails.

## Unresolved Cross-Chunk References

- The first visible lines are inside `tg3_reset_hw()`; earlier reset setup, variable declarations, initial block halts, PCI/GRC programming, ring initialization preconditions, and `tg3_halt()` behavior are outside this chunk.
- IRQ handlers (`tg3_msi`, `tg3_msi_1shot`, `tg3_interrupt`, `tg3_interrupt_tagged`, `tg3_test_isr`) and NAPI poll logic are defined earlier and are required to understand runtime packet completion and status updates.
- Ring allocation/free/init helpers, TX descriptor helpers, RX buffer helpers, and `__tg3_start_xmit()` are outside this chunk but are invoked by start/stop/self-test paths.
- PHY, APE/ASF, firmware-load, PTP, NVRAM read/write/lock, and power-down helpers are mostly earlier definitions; this chunk documents call sites and state usage but not their internals.
- `struct tg3`, `struct tg3_napi`, `struct tg3_hw_stats`, `struct tg3_ethtool_stats`, register constants, firmware names, flag bit definitions, and descriptor layouts are defined in headers or earlier ranges.
- PCI ID table `tg3_pci_tbl` and module metadata are outside the chunk except for final `tg3_driver` binding.

