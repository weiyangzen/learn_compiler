# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.h

## Purpose

`main.h` is the shared internal interface for the `brcmsmac` main driver core. It defines driver-wide constants, bitfield helpers, hardware and common-driver state structures, BSS configuration state, antenna/protection/STF state, and the exported function prototypes implemented mainly in `main.c`. It is the contract between the central driver implementation and neighboring modules such as PHY, channel management, AMPDU, antenna selection, STF, DMA, and the mac80211-facing wrapper.

The header is not a standalone abstraction layer; it exposes substantial internal state. Other brcmsmac files can inspect and mutate fields in `struct brcms_c_info`, `struct brcms_hardware`, and `struct brcms_band`, so layout and semantic changes here have broad impact.

## Important APIs and Data Structures

Important constants include:

- `INVCHANNEL`, `MAXCOREREV`, and the `D11CONF` compile-time check for supported D11 core revisions.
- `BRCMS_MAXMODULES`, the fixed size of the module down-callback table.
- `SEQNUM_SHIFT`, `SEQNUM_MAX`, `TXFID_*` masks/shifts, and `NTXRATE` for sequence, frame ID, and TX reporting conventions.
- `BRCMS_MAX_MAC_SUSPEND` for the bounded MAC suspend wait.
- `TXOFF`, the required TX headroom for Broadcom D11 and PHY headers.
- `BITFIELD_MASK`, `GFIELD`, and `SFIELD`, used by retry/WME bitfield manipulation.
- `DEF_RXINTMASK`, `DEF_MACINTMASK`, and `I_ERRORS`, which define default interrupt coverage and FIFO error aggregation.
- `NFIFO`, `MAXTXPKTS`, `MAXTXFRAMEBURST`, and `MAXFRAMEBURST_TXOP`, which parameterize TX/RX FIFO and burst behavior.
- `BRCMS_WAKE_OVERRIDE_*` and `BRCMS_PLLREQ_*`, which name hardware wake and PLL hold reasons.
- `CHANNEL_BANDUNIT()` and `OTHERBANDUNIT()` helpers for 2.4 GHz/5 GHz band indexing.

Important structures:

- `struct brcms_protection` tracks 802.11g/11n protection policy, user overrides, overlap/OBSS state, Greenfield/non-Greenfield constraints, and preamble override policy.
- `struct brcms_stf` tracks transmit/receive chain configuration, stream counts, antenna overrides, PHY TX antenna encoding, single-stream operation mode, LDPC, selected TX cores, and spatial policy.
- `struct brcms_core` represents per-MAC-core state, including per-FIFO TX availability pointers and a MAC statistics snapshot.
- `struct brcms_band` represents common per-band state: band type/unit, PHY/radio identity, PHY handle, gmode, hardware/default ratesets, basic-rate lookup table, STF defaults, 40 MHz capability, antenna gain, contention windows, and mac80211 supported-band data.
- `struct modulecb` stores a module name, handle, and down callback for `brcms_c_module_register()`.
- `struct brcms_hw_band` mirrors lower-level per-band hardware state: MHF shadow values, PHY identity/handle, core flags, contention windows, and band-specific STF mode.
- `struct brcms_hardware` is the BMAC hardware state: DMA handles, chip/board identity, BCMA/SI/core handles, PHY shim/shared PHY, active/per-band hardware pointers, retry limits, clocks, core reset status, FIFO and SHM configuration, PLL/wake/mute state, antenna selection, and cached MAC address.
- `struct brcms_c_info` is the principal common-driver state: public/mac80211 wrapper pointers, hardware pointer, interrupt masks/status, common core/band pointers, AMPDU/antsel/channel modules, identity fields, timers, filter flags, BSS/default BSS state, protection/STF/rate/channel/retry/power/beacon/probe configuration, current vif, primary SCB, and wiphy.
- `struct antsel_info` stores antenna-selection module state.
- `enum brcms_bss_type` and `struct brcms_bss_cfg` describe station/AP/adhoc mode, SSID, BSSID, current BSS, and owning `brcms_c_info`.

Exported APIs include TX FIFO submission, FIFO sizing, gmode/nmode/rates/channel configuration, promiscuous filter programming, duration/rate helpers, probe/beacon update, DMA packet invalidation, low-level shared-memory/object-memory access, hardware reset/clock/channel/antenna programming, wake overrides, and SCB initialization.

## Control Flow

This header shapes the major control flows implemented in `main.c`.

During attach, `brcms_c_info`, `brcms_hardware`, common band/core arrays, hardware band arrays, `brcms_protection`, `brcms_stf`, `modulecb`, default BSS, and BSS config allocations are wired together. `brcms_c_info` owns the high-level view; its `hw` field points to `brcms_hardware`, while both structures maintain active band pointers that must remain synchronized during band switching.

During initialization and up/down transitions, interrupt masks from `DEF_MACINTMASK`/`DEF_RXINTMASK`, wake override bits, PLL request bits, MAC suspend depth, and clock booleans coordinate safe access to the D11 core. `brcms_hardware` carries the cached register/hardware state, while `brcms_c_info` carries software-visible state such as `pub->up`, watchdog timers, channel, rates, protection, and beacons.

During TX, queue mapping and descriptor availability flow through `NFIFO`, `txavail`, `TXOFF`, `TXFID_*`, retry-limit bitfield helpers, and `brcms_c_txfifo()`. `struct brcms_stf`, `struct brcms_band`, and rate/protection state are consumed to produce PHY TX controls and duration fields.

During RX and interrupt handling, `DEF_MACINTMASK`, `I_ERRORS`, `struct brcms_core::macstat_snapshot`, DMA handles, and filter flags control what interrupts are taken, which DMA rings are serviced, and how statistics/errors are sampled.

During channel or band changes, `CHANNEL_BANDUNIT()`, `OTHERBANDUNIT()`, `brcms_band`, `brcms_hw_band`, and PHY handles determine which common and hardware state is active and which rates, contention windows, host flags, and PHY settings must be reprogrammed.

## Dependencies

`main.h` includes Linux Ethernet address helpers through `<linux/etherdevice.h>`, Broadcom utility definitions through `<brcmu_utils.h>`, and local driver contracts through `types.h`, `d11.h`, and `scb.h`. It assumes many constants and types from those headers, including D11 interrupt bits, shared-memory offsets, PHY/rate constants, FIFO IDs, `struct brcms_pub`, `struct brcms_info`, `struct brcms_bss_info`, `struct brcms_c_rateset`, `struct brcms_phy_pub`, `struct scb`, and `struct d11regs`-related definitions.

The prototypes declared here depend on kernel/mac80211-visible types such as `struct sk_buff`, `struct ieee80211_sta`, `struct ieee80211_vif`, `struct ieee80211_supported_band`, and `struct wiphy`. They also depend on internal types from other brcmsmac modules, including `struct txpwr_limits`, `struct brcms_antselcfg`, `struct ampdu_info`, `struct brcms_cm_info`, `struct brcms_timer`, and `struct dma_pub`.

## Integration Points

The header is included by `main.c` and by other brcmsmac modules that need to call central driver services or access shared state. Key integration points are:

- mac80211 wrapper code uses `brcms_c_info`, `brcms_pub`, BSS state, beacon/probe functions, TSF/power/channel helpers, TX headroom via `brcms_c_get_header_len()` from `main.c`, and mode start helpers declared elsewhere or nearby.
- AMPDU code integrates through `struct ampdu_info`, SCB state, `brcms_c_inval_dma_pkts()`, shared-memory access, and TX status paths.
- PHY/STF/antsel/channel modules consume `struct brcms_band`, `struct brcms_stf`, `struct brcms_hardware`, antenna fields, chain counts, PHY capabilities, channel helpers, and BMAC clock/reset/channel APIs.
- DMA integration is exposed through per-FIFO `struct dma_pub *di[NFIFO]`, TX availability pointers, `brcms_c_txfifo()`, `brcms_b_xmtfifo_sz_get()`, and DMA invalidation.
- Firmware/shared-memory integration is exposed through `brcms_b_read_shm()`, `brcms_b_write_shm()`, template RAM, object memory copy helpers, rate-table offsets, host flags, and wake overrides.

## Risks

- The central structs expose mutable internal fields directly. Callers can bypass intended sequencing, especially around clocks, active band pointers, interrupt masks, and MAC suspend state.
- `struct brcms_c_info` and `struct brcms_hardware` duplicate or mirror several concepts, including active band, clocks, retry limits, and identity fields. Desynchronization can lead to register programming on the wrong band or stale software decisions.
- Fixed limits such as `BRCMS_MAXMODULES`, `NFIFO`, `MAXCOREREV`, and array sizes are baked into allocations and loops. Extending hardware support or module count requires coordinated changes.
- Bitfield macros rely on a naming convention where fields have `_M` and `_S` definitions. Misnamed fields fail at compile time, but wrong masks/shifts can silently corrupt register or SHM values.
- Wake override and PLL request bits are reference-like masks, not true reference counts. Clearing the wrong bit or failing to clear it can leave the device over-awake or underpowered.
- `TXOFF` is an ABI-like requirement for SKB headroom. Any caller that does not reserve enough headroom will break descriptor/PLCP prepend logic.
- Compile-time `D11CONF` validation rejects unsupported core revisions. Adding support for newer revisions needs updates in both configuration masks and implementation tables/init paths.

## Test and Build Signals

Build signals are strong for this header because changes affect most of the brcmsmac compilation unit graph. A successful kernel/module build with `CONFIG_BRCMSMAC` enabled validates include dependencies, struct field users, prototype compatibility, D11 configuration masks, and array sizes. Warnings around missing prototypes, incompatible pointer types, incomplete structs, or out-of-bounds array assumptions are especially relevant after edits.

Runtime signals for this contract appear in `main.c` behavior: successful attach and up paths imply that `brcms_c_info`/`brcms_hardware` relationships, band arrays, PHY handles, DMA handles, interrupt masks, timers, and public state were initialized coherently. TX/RX traffic with queue stop/wake, channel changes, beacon/probe updates, RF-kill transitions, and clean down/detach validate that the shared fields and exported APIs are being used in the expected order. Negative signals include unsupported core-revision build failures, attach allocation failures, wrong FIFO sizing, bad MAC address state, dead-chip paths from clock misuse, and stuck MAC suspend/wake behavior.
