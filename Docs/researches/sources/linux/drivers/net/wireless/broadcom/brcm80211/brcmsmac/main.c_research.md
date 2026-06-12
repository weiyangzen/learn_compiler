# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.c

## Purpose

`main.c` is the central implementation file for the Broadcom `brcmsmac` soft-MAC wireless driver core. It bridges mac80211-facing driver operations to the D11 hardware, PHY, DMA engines, firmware microcode, channel manager, AMPDU aggregation, antenna selection, and runtime timers. The file owns most of the device lifecycle: allocation and attach, hardware bring-up, core reset and initialization, interrupt processing, TX/RX packet handling, channel/rate/beacon programming, watchdog/radio monitoring, and shutdown/detach.

The code is split conceptually between `brcms_c_*` common-driver logic and `brcms_b_*` low-level hardware/BMAC logic. Common-driver functions maintain `struct brcms_c_info`, mac80211-visible state, BSS configuration, rates, timers, and software policy. BMAC functions manipulate `struct brcms_hardware`, BCMA/D11 registers, shared memory, DMA rings, PHY clocks, firmware templates, and per-band hardware state.

## Important APIs and Data Structures

- `brcms_c_attach()` allocates and initializes the driver core, calls low-level hardware attach, sets up bands, rates, STF/antenna state, modules, timers, and channel manager, then returns `struct brcms_c_info *`.
- `brcms_c_detach()` tears down BMAC, timers, channel/module state, and all allocations. It returns a count of callbacks still pending.
- `brcms_c_up()` brings the interface operational: powers hardware, handles RF-kill/radio-disabled state, resets and initializes the core via `brcms_init()`, enables interrupts, programs WME retries, starts watchdog, and syncs antenna/LDPC state.
- `brcms_c_down()` marks the interface nonoperational, disables interrupts, calls module down callbacks, cancels watchdog, mutes PHY, resets/disables hardware, and clears clock state.
- `brcms_c_init()` performs active core initialization after reset: calls `brcms_b_init()`, writes MAC/BSSID, sets channel and rates, programs probe response timeout, duty cycle, AMPDU SHM, EDCF/WME parameters, firmware version, and enables the MAC.
- `brcms_c_isr()`, `brcms_c_intrsupd()`, and `brcms_c_dpc()` implement first-level and deferred interrupt handling.
- `brcms_c_sendpkt_mac80211()`, `brcms_c_d11hdrs_mac80211()`, `brcms_c_tx()`, and `brcms_c_txfifo()` convert mac80211 SKBs into D11 descriptors/PLCP headers and submit them to DMA.
- `brcms_b_txstatus()` and `brcms_c_dotxstatus()` consume firmware TX status, report completion to mac80211, wake stopped queues, and invoke AMPDU status handling.
- `brcms_b_recv()`, `brcms_c_recv()`, `prep_mac80211_status()`, and `brcms_c_recvctl()` pull DMA RX frames, normalize RX headers, build `ieee80211_rx_status`, trim PLCP/FCS, and submit frames to mac80211.
- `brcms_c_set_channel()`, `brcms_c_set_chanspec()`, `brcms_b_set_chanspec()`, and `brcms_b_setband()` coordinate channel changes, multi-band switching, PHY channel programming, and MAC suspend/resume.
- `brcms_c_set_gmode()`, `brcms_c_set_nmode()`, `brcms_c_set_rateset()`, and related helpers maintain legacy/HT rate sets and basic-rate lookup tables.
- `brcms_c_update_beacon()`, `brcms_c_set_new_beacon()`, `brcms_c_update_probe_resp()`, and `brcms_c_set_new_probe_resp()` write beacon/probe response templates and shared-memory metadata.
- `brcms_c_module_register()` and `brcms_c_module_unregister()` provide a fixed callback registry for module down handlers.

Important local tables include WME FIFO/access-category mappings, per-core-revision TX FIFO sizes, default EDCF parameters, supported device/chip matching, and PLCP/rate conversion helpers. The primary structures are declared in `main.h`, especially `struct brcms_c_info`, `struct brcms_hardware`, `struct brcms_band`, `struct brcms_hw_band`, `struct brcms_bss_cfg`, `struct brcms_protection`, and `struct brcms_stf`.

## Control Flow

Attach starts in `brcms_c_attach()`. It allocates common state via `brcms_c_attach_malloc()`, initializes defaults with `brcms_c_info_init()`, then delegates hardware discovery/setup to `brcms_b_attach()`. Low-level attach validates chip/core/board IDs, powers and resets the D11 core, attaches PHY/shared PHY/shim state, creates DMA engines for the WME FIFOs, derives band state, reads the MAC address from SPROM, and leaves hardware in the down state with clocks off. Common attach then initializes per-band rates and antenna/STF state, attaches antsel/AMPDU/STF modules, initializes timers, attaches the channel manager, and seeds default BSS/HT settings.

Bring-up starts in `brcms_c_up()`. It rejects removed or hardware-off devices, powers hardware with `brcms_b_hw_up()` if needed, checks hardware radio-disable, prepares the bus/core via `brcms_b_up_prep()`, marks the clock active, initializes the full driver through `brcms_init()`/`brcms_c_init()`, handles pending band initialization, enables interrupts with `brcms_b_up_finish()`, writes retry settings to shared memory, starts the watchdog timer, and syncs PHY/STF/LDPC state.

Core initialization is layered. `brcms_b_init()` forces fast clock, disables interrupts, selects the band and channel, runs PHY calibration, initializes the core through `brcms_b_coreinit()`, performs band-specific initialization via `brcms_b_bsinit()`, restores interrupts, and records that the MAC starts suspended. `brcms_b_coreinit()` resets the PSM, downloads microcode, waits for firmware self-suspend, initializes GPIOs and D11 tables, fixes TX FIFO sizing, configures interrupts, retry limits, DMA rings, and RX buffer posting.

Interrupt flow starts with `brcms_c_isr()`, which reads and clears masked D11 interrupt status through `wlc_intstatus()`, stores bits in `wlc->macintstatus`, and asks the upper driver to schedule DPC work. `brcms_c_dpc()` consumes saved bits: TX status (`MI_TFS`), TBTT/ATIM, RX DMA (`MI_DMAINT`), noise samples, firmware watchdog (`MI_GP0`), RF-disable changes, timer timeouts, and beacon template availability. Bounded DPC processing requeues remaining TX/RX work by restoring bits in `wlc->macintstatus`.

TX flow starts when mac80211 passes an SKB through `brcms_c_sendpkt_mac80211()`. `brcms_c_d11hdrs_mac80211()` prepends D11 TX and PLCP headers, assigns sequence/frame IDs, maps mac80211 rate-control data to Broadcom ratespecs, chooses RTS/CTS, computes durations, fills PHY control words, and adjusts WME TXOP/fragment thresholds. `brcms_c_tx()` chooses a DMA FIFO from the SKB queue mapping, handles BCMC frame ID SHM updates, and calls `brcms_c_txfifo()`. The DMA path stops mac80211 queues when descriptors fall below `TX_HEADROOM`; TX status later wakes queues when descriptors recover.

RX flow is driven by DPC on `MI_DMAINT`. `brcms_b_recv()` pulls bounded batches from DMA, refills RX buffers, endian-fixes `struct d11rxhdr`, and calls `brcms_c_recv()`. The common RX path strips hardware offset/padding, drops unsupported A-MSDU and unwanted FCS-error frames, computes mac80211 RX metadata including TSF, frequency, signal, rate/MCS, bandwidth, GI, and CRC flags, then calls `ieee80211_rx_irqsafe()`.

Shutdown flows through `brcms_c_down()`. It guards against recursive down, disables interrupts and puts the PHY down, invokes registered module down callbacks, cancels watchdog, clears `pub->up`, unmutes PHY, resets/disables the core with `brcms_b_down_finish()`, powers down PCI/xtal when possible, and marks the common clock off. Detach is a stronger teardown and should avoid register access after the hardware is down.

## Dependencies

This file depends heavily on Linux kernel networking and bus APIs: `net/mac80211.h`, `net/cfg80211.h`, `linux/if_ether.h`, `linux/pci_ids.h`, SKB helpers, `ieee80211_*` TX/RX/status APIs, BCMA bus register access, and SPROM/PCI data. It also depends on Broadcom common and brcmsmac-local subsystems:

- `rate.h` for ratesets, rate encodings, MCS tables, and ratespec helpers.
- `phy/phy_hal.h` for PHY attach/init/channel/power/RSSI/calibration/watchdog operations.
- `channel.h` for channel validation and power-limit programming.
- `antsel.h` and `stf.h` for antenna selection and space-time formatting.
- `ampdu.h` for aggregation attach, TX status, SHM, and MAC address updates.
- `mac80211_if.h` for the outer `struct brcms_info`, timers, reset/down/init wrappers, rfkill, and interrupt wrappers.
- `ucode_loader.h` for firmware image/init tables.
- `dma.h` for DMA attach/reset/tx/rx/reclaim/walk/flow-control operations.
- `soc.h`, `aiutils.h`, `chipcommon.h`, and `brcm_hw_ids.h` for chip/backplane/clock/board identification.
- `d11.h`, `types.h`, and `main.h` for register offsets, shared-memory constants, descriptors, driver structs, and exported prototypes.

## Integration Points

The major external integration point is mac80211. This file consumes mac80211 TX control/rate metadata, reports `ieee80211_tx_status_irqsafe()`, sends RX frames with `ieee80211_rx_irqsafe()`, stops/wakes queues, reads configured channel from `ieee_hw->conf.chandef.chan`, and stores firmware version in `wiphy->fw_version`.

The second major integration is the D11/BCMA hardware layer. Register access is through `bcma_read*`, `bcma_write*`, `bcma_set*`, `bcma_mask*`, and BCMA core enable/disable/PCI up/down calls. Hardware programming is often staged through shared memory via `brcms_b_read_shm()`, `brcms_b_write_shm()`, `brcms_b_copyto_objmem()`, `brcms_b_copyfrom_objmem()`, and template RAM writes.

PHY/channel integration is pervasive. Channel changes, TX power limits, clock state, radio enable/disable, calibration, RSSI, antenna selection, LDPC, bandwidth, and watchdog all call into `wlc_phy_*` and `brcms_c_channel_*` helpers. AMPDU, STF, and antsel modules attach during common attach and are called from TX status, MAC address changes, init, and antenna/rate decisions.

Firmware integration includes microcode download, init tables keyed by D11 core revision and PHY type, host flags (`MHF*`), firmware self-suspend/wake overrides, beacon/probe templates, rate tables, retry limits, MAC stats, and PSM watchdog handling.

## Risks

- Hardware state is guarded by several overlapping booleans and counters (`pub->up`, `pub->hw_up`, `wlc->clk`, `hw->clk`, `hw->sbclk`, `hw->up`, `mac_suspend_depth`). Incorrect sequencing can cause register access while clocks are off or leave firmware asleep/awake incorrectly.
- Many operations require the MAC to be suspended and later re-enabled. Missing a paired `brcms_c_enable_mac()` or underflowing `mac_suspend_depth` would stall traffic or corrupt hardware state.
- Shared-memory and template-RAM writes assume even offsets/lengths, firmware-specific layouts, and selected core/band context. A wrong chanspec/band selection can program the wrong PHY or stale SHM.
- TX descriptor creation is sensitive to SKB headroom, rate-control flags, fallback rates, HT width, RTS/CTS duration math, and queue mapping. Errors can surface as failed transmissions, firmware underflow, or incorrect mac80211 rate feedback.
- RX path intentionally drops A-MSDU, and FCS-error frames are only passed when filters request them. Feature changes here can alter mac80211-visible behavior.
- Bounded DPC processing relies on re-setting interrupt bits for remaining work. Lost bits can starve TX/RX completion; repeated bits can reschedule indefinitely.
- Several failure paths call broad reset/fatal-error helpers. Small hardware anomalies may trigger full device reset.
- Attach/detach paths allocate multiple nested structures and modules. Partial attach failures rely on `brcms_c_detach()` and `brcms_c_detach_mfree()` to free only initialized pieces.
- Multi-band support duplicates state between common and hardware band arrays. Band switching must keep `wlc->band` and `wlc_hw->band` synchronized.

## Test and Build Signals

Compile-time coverage should catch missing prototypes, register constants, and struct layout mismatches because `main.c` includes the main driver headers and kernel/mac80211 APIs. Useful build targets are the Linux kernel object/module containing `drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.o` with `CONFIG_BRCMSMAC` enabled, plus configurations that include the supported D11/PHY revisions used by `CONF_HAS`, `NCONF_HAS`, and `LCNCONF_HAS`.

Runtime signals are mostly hardware-driven: successful attach should identify a supported PCI/SOC device, validate SHM access, attach PHY and DMA, and expose a nonzero MAC address. Bring-up should load microcode, read firmware revision into `wiphy->fw_version`, enable interrupts, post RX buffers, and start watchdog. TX/RX validation should show mac80211 queues stopping/waking under DMA pressure, TX status callbacks returning SKBs, RX frames arriving with sane rate/frequency/RSSI metadata, and AMPDU completions routed through the AMPDU module. Negative signals include `validate_chip_access` failures, unsupported core/PHY logs, `ucode did not self-suspend`, TX FIFO mismatch, DMA reset failures, PSM watchdog (`MI_GP0`), FIFO underflow/overflow errors, and repeated dead-chip/device-removed paths.
