# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_21d1eb5676ee_0001: lines 1-8257
- chunk_a74e93346925_0002: lines 8258-12346

## Synthesized Findings

### chunk_21d1eb5676ee_0001 lines 1-8257

# Chunk Research: chunk_21d1eb5676ee_0001

Source path: `sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`  
Line range: 1-8257

## Scope

This chunk covers the first major part of `rt2800lib.c`, the generic Ralink/MediaTek rt2800 support library shared by bus-specific rt2x00 drivers. It includes module setup, low-level BBP/RF/RFCSR/EEPROM access helpers, firmware loading, TX/RX descriptor processing, TX status handling, watchdogs, beacon programming, debugfs/LED hooks, encryption/WCID/STA configuration, BSS/channel/antenna/ERP configuration, TX power and gain calibration, link tuning, common MAC register initialization, BBP initialization, RX filter calibration, normal RF mode setup, and the beginning of chip-specific RFCSR initialization through an incomplete `rt2800_init_rfcsr_3883()` body at the chunk boundary.

## APIs And Entry Points

Exported APIs visible in this chunk:

- `rt2800_mcu_request()` sends firmware/MCU mailbox commands for non-SoC devices through `H2M_MAILBOX_CSR` and `HOST_CMD_CSR`.
- `rt2800_wait_csr_ready()`, `rt2800_wait_wpdma_ready()`, and `rt2800_disable_wpdma()` gate startup/shutdown around stable CSR and idle DMA state.
- `rt2800_get_txwi_rxwi_size()` selects TXWI/RXWI descriptor sizes by chipset.
- `rt2800_check_firmware()` validates firmware size/version shape and per-block CRC; `rt2800_load_firmware()` wakes/initializes hardware, writes firmware through the bus driver, waits for `PBF_SYS_CTRL_READY`, and sends the USB boot signal.
- `rt2800_write_tx_data()` fills the TXWI descriptor from `txentry_desc`; `rt2800_process_rxwi()` parses RXWI into `rxdone_entry_desc`, converts AGC RSSI, and strips RXWI from the skb.
- `rt2800_txdone_entry()`, `rt2800_txdone()`, `rt2800_txstatus_timeout()`, `rt2800_txstatus_pending()`, and `rt2800_txdone_nostatus()` reconcile hardware TX status FIFO entries with software queues.
- `rt2800_watchdog()` detects DMA-busy or queue-hang conditions and restarts mac80211 hardware when requested by the `watchdog` module parameter.
- `rt2800_write_beacon()` and `rt2800_clear_beacon()` write/clear beacon SRAM slots and maintain beacon offset registers.
- `rt2800_rt2x00debug` exposes CSR/EEPROM/BBP/RF/RFCSR debugfs access when `CONFIG_RT2X00_LIB_DEBUGFS` is enabled.
- `rt2800_rfkill_poll()` reads the hardware rfkill GPIO source.
- `rt2800_config_shared_key()`, `rt2800_config_pairwise_key()`, `rt2800_sta_add()`, `rt2800_sta_remove()`, and `rt2800_pre_reset_hw()` manage hardware WCID/key tables and station-to-WCID state.
- `rt2800_config_filter()`, `rt2800_config_intf()`, `rt2800_config_erp()`, `rt2800_config_ant()`, and `rt2800_config()` apply mac80211 filter, interface, ERP/HT, antenna, channel, power, retry, and power-save settings.
- `rt2800_gain_calibration()` recalculates TX power for the current channel; `rt2800_vco_calibration()` triggers periodic RF VCO calibration and restores TX PA pins.
- `rt2800_link_stats()`, `rt2800_reset_tuner()`, and `rt2800_link_tuner()` update link quality counters and dynamic VGC levels.

Important static/internal entry points:

- Register helpers: `rt2800_bbp_read/write()`, `rt2800_rfcsr_read/write()`, banked RFCSR helpers, BBP DCOC/GLRT helpers, legacy `rt2800_rf_write()`, and EEPROM map/read/write helpers.
- Channel programming fanout: `rt2800_config_channel()` dispatches to RF-specific implementations for RF2xxx, RF3xxx, RF3052, RF3053, RF3290, RF3322, RF3853, RF53xx, RF55xx, and RF7620.
- TX power programming fanout: `rt2800_config_txpower()` dispatches to RT3593/RT3883, RT6352, or legacy RT28xx algorithms.
- Initialization fanout: `rt2800_init_registers()` performs common MAC/PBF/protection/key/queue/timer setup; `rt2800_init_bbp()` dispatches to chip-specific BBP setup; RFCSR setup functions begin with `rt2800_init_rfcsr_305x_soc()` and continue through the partial `rt2800_init_rfcsr_3883()`.

## Control Flow

Early device bring-up in this chunk is staged around hardware readiness. Firmware validation happens before loading. `rt2800_load_firmware()` optionally enables WLAN for RT3290, disables autowakeup, waits for CSR readiness, handles PCI/PCIe power clock quirks, disables WPDMA, writes firmware through `rt2800_drv_write_firmware()`, waits for PBF readiness, disables DMA again, clears MCU/BBP mailbox registers, and sends a USB boot signal when needed.

Register access control is centralized through busy-bit wait loops. BBP and RFCSR accesses take `rt2x00dev->csr_mutex`, poll indirect access registers via `WAIT_FOR_BBP`, `WAIT_FOR_RFCSR`, `WAIT_FOR_RFCSR_MT7620`, `WAIT_FOR_RF`, and `WAIT_FOR_MCU`, then encode register number/data fields with `rt2x00_set_field*()`. RT6352/MT7620 RFCSR access uses alternate bitfields.

TX flow starts in `rt2800_write_tx_data()`, which writes TXWI words for PHY mode, MCS, AMPDU, ACK, WCID/key index, byte count, queue id, and packet id. Completion flow drains `rt2x00dev->txstatus_fifo` in `rt2800_txdone()`, maps status queue id to a TX queue, checks the done entry, validates WCID/ACK/PID against the original TXWI, and calls either matched `rt2x00lib_txdone()` or nomatch `rt2x00lib_txdone_nomatch()` with fallback/retry metadata. Timeout and no-status handling provide failure completion for IO-failed or stale pending entries.

RX flow in this chunk is descriptor-only. `rt2800_process_rxwi()` reads RXWI fields, sets cipher, size, MCS/rate mode, HT flags, bandwidth, RSSI via EEPROM-calibrated AGC conversion, and removes RXWI bytes from the skb. Actual DMA receive refill/interrupt code is outside this chunk and likely bus-specific.

Configuration flow routes from `rt2800_config()`: LNA gain is recalculated first, channel changes snapshot survey counters before calling `rt2800_config_channel()` and TX power programming, power-only changes re-run TX power, retry-limit changes update `TX_RTY_CFG`, and power-save changes program `AUTOWAKEUP_CFG` and call the library `set_device_state` operation. Channel configuration is the densest path: it clamps EEPROM channel powers, dispatches by RF chipset to PLL/RFCSR programming, then applies shared BBP bandwidth, HT40 polarity, LNA/PA pin, GPIO, AGC, IQ calibration, and statistics reset steps.

Initialization flow in `rt2800_init_registers()` first disables DMA and calls a bus/device hook `rt2800_drv_init_registers()`, then writes common MAC defaults. It has long chipset-specific branches for TX switch settings, coexistence, ALC, TXBF, AMPDU length, protection registers, USB DMA options, retry/fallback tables, WCID/key cleanup, beacon slot cleanup, clock-cycle calibration, and channel statistics timer setup. BBP initialization then dispatches by `chip.rt`, writes defaults, and for most chips overlays EEPROM BBP entries after chip defaults. RFCSR initialization functions follow the same pattern: write fixed RFCSR defaults, run calibration, apply LED open-drain and normal-mode setup, and preserve calibration results in `rt2800_drv_data`.

## State And Data

Key device state touched in this chunk:

- `rt2x00dev->csr_mutex` serializes indirect BBP/RF/RFCSR/MCU transactions.
- `rt2x00dev->chip.rt` and `rt2x00dev->chip.rf` drive nearly all chipset/RF conditional behavior.
- `rt2x00dev->default_ant`, `curr_band`, `rf_channel`, `lna_gain`, `freq_offset`, `tx_power`, `long_retry`, and device flags influence channel, RSSI, power, and TX status behavior.
- `rt2x00dev->txstatus_fifo`, queue flags, queue watchdog fields, and queue indices model TX completion and hung queue detection.
- `rt2x00dev->chan_survey[]` accumulates hardware idle/busy counters before channel switching and during watchdog checks.
- `rt2800_drv_data` stores per-driver mutable calibration and station state: `calibration_bw20`, `calibration_bw40`, `bbp25`, `bbp26`, `txmixer_gain_24g`, `txmixer_gain_5g`, `sta_ids`, `wcid_to_sta`, `ampdu_factor_cnt`, and `max_psdu`.
- EEPROM maps `rt2800_eeprom_map` and `rt2800_eeprom_map_ext` abstract different EEPROM layouts for regular vs RT3593/RT3883 devices.
- Hardware tables programmed here include shared/pairwise key memory, WCID attributes, IV/EIV entries, shared key mode registers, beacon SRAM, TX power registers, fallback tables, protection registers, and BBP/RFCSR banks.

The module-level `modparam_watchdog` defaults to `RT2800_WATCHDOG_DMA_BUSY` and controls which watchdog mechanisms are enabled once copied into link state elsewhere.

## Dependencies

This chunk depends heavily on the rt2x00 core and local headers:

- `rt2x00.h`, `rt2800lib.h`, and `rt2800.h` provide device structs, queue helpers, register addresses, field definitions, chip/RF predicates, EEPROM constants, TXWI/RXWI layouts, and exported prototypes.
- Bus-specific hooks/macros such as `rt2800_register_read/write`, `rt2800_register_write_lock`, `rt2800_register_multiwrite`, `rt2800_drv_write_firmware`, `rt2800_drv_get_txwi`, `rt2800_drv_get_dma_done`, and `rt2800_drv_init_registers` are declared elsewhere and implemented by PCI/USB/SOC glue.
- mac80211/cfg80211 types and callbacks provide `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_conf`, `ieee80211_channel`, BSS changed flags, channel definitions, TX status structures, and restart/survey expectations.
- Linux kernel helpers include CRC-CCITT, skb manipulation, kfifo, bitops, RCU, mutexes, clocks, module parameters, nvmem-adjacent headers, sleeping/delay primitives, LEDs, and debugfs support.
- Hardware/firmware dependencies include the rt2800 MCU mailbox protocol, firmware block size/CRC format, EEPROM calibration fields, and undocumented vendor-derived register constants.

## Risks And Edge Cases

- Indirect BBP/RF/RFCSR accesses rely on busy bits clearing within fixed retry counts. Failed waits can return all-ones values that propagate as `0xff` register data; callers often proceed without local error handling.
- Many chipset branches write magic register values from vendor behavior. Several comments mark unresolved or suspicious behavior (`TODO`, `FIXME`, "overwrite", unknown TXBF, missing RX IQ calibration, incomplete RF filter calibration), so regressions can be hardware-specific and hard to validate without the affected chip.
- `rt2800_config_channel_rf53xx()` indexes 14-entry per-channel arrays with `rf->channel - 1`; it assumes 2.4 GHz channel numbers 1-14 for those paths. Invalid channel data would produce out-of-bounds access.
- TX status matching can fall back to nomatch handling for aggregate cases or missing entries. The code explicitly notes that unmatched entries may report no retries, which can mislead rate control.
- `rt2800_write_beacon()` mutates and frees `entry->skb`; padding failure leaves `entry->skb = NULL` after `skb_pad()` frees it. Callers must treat beacon skb ownership as consumed.
- Watchdog reset is skipped while scanning, but DMA-busy/hung counters are otherwise persistent across ticks and can trigger `ieee80211_restart_hw()`. False positives depend on queue progress and coherent interrupt bits.
- Power calibration combines EEPROM by-rate values, TSSI boundaries, regulatory limits, HT40 compensation, and per-chip clamps. There are signed/unsigned conversions and known vendor quirks, especially RT6352 replacing value `0x20` with `0x21`.
- `rt2800_vco_calibration()` disables PA pins before calibration and restores only selected chain/band pins afterward. Unsupported RF chips hit `WARN_ONCE()` and return before restoring after the initial TX pin disable only if they reach the default case after disabling, which is a notable failure risk for new RF IDs.
- Initialization clears large hardware tables: 256 WCIDs, 256 IV/EIV entries on non-reset starts, and 8 beacon slots. Reset paths intentionally preserve IVs, so reset vs cold-start flag correctness matters for encrypted connections.
- Clock-cycle setup for SoC falls back to rate `125` if bus/cpu clocks are unavailable; wrong clock assumptions can affect timing registers.
- This chunk ends mid-function in `rt2800_init_rfcsr_3883()`, so any finalization, normal-mode setup, or calls after line 8257 are not visible here.

## Unresolved Cross-Chunk References

- The rest of `rt2800_init_rfcsr_3883()` starts in this chunk but continues after line 8257. Any concluding BBP writes, frequency calibration, normal-mode setup, or return path for RT3883 RFCSR initialization must be verified in the next chunk.
- Later RFCSR initialization functions listed by the full symbol table but not in this range include RT5390, RT5392, RT5592, RT6352 and deeper RT6352 calibration helpers. The top-level `rt2800_init_rfcsr()` dispatcher is also outside this chunk.
- Radio enable/disable, EEPROM/efuse/nvmem loading, EEPROM validation/probing, hardware mode probing, key sequence retrieval, RTS threshold, TX queue config, TSF, AMPDU action, and survey callbacks are all outside this chunk and must be integrated with the exported/config paths summarized here.
- Bus-specific register operations and DMA/FW hooks are external to this file or outside this chunk, so this report infers their role from call sites only.
- Several state fields used here are initialized later or elsewhere: `drv_data->txmixer_gain_*`, `rt2x00dev->freq_offset`, `link.watchdog`, hardware capability flags, antenna defaults, `curr_band`, and station private WCID state.

## Chunk-Level Summary

Lines 1-8257 implement most of the operational core for rt2800 devices: safe indirect register access, firmware loading, descriptor handling, status reconciliation, runtime configuration, calibration, and common initialization. The code is highly stateful and hardware-driven, with large switch trees over RT/RF chip IDs and many register sequences derived from vendor behavior. The dominant maintenance risk is that small ordering or bitfield changes can affect only specific chip revisions, bands, antenna configurations, or bus types, while visible error propagation is limited for most BBP/RFCSR programming paths.


### chunk_a74e93346925_0002 lines 8258-12346

# Chunk Research: chunk_a74e93346925_0002

Source path: `sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800lib.c`
Line range: 8258-12346

## Scope

This chunk covers the tail of RFCSR initialization code, RT5390/RT5392/RT5592/RT6352 RF setup, RT6352 calibration helpers, radio enable/disable, EEPROM/efuse/nvmem loading and validation, hardware probing, channel tables, and the mac80211 callback exports at the end of `rt2800lib.c`. The first visible lines are inside a function that began in the previous chunk; the last visible lines are module metadata and the end of the file.

## APIs and Entry Points

Exported driver-library APIs in this chunk:

- `rt2800_enable_radio()` initializes MAC registers, wakes BBP/RF, sends MCU boot/current commands, initializes BBP and RFCSR state, enables TX/RX DMA and MAC RX/TX, and pushes LED configuration to the MCU.
- `rt2800_disable_radio()` disables WPDMA, waits for DMA readiness, then clears MAC TX/RX enable bits.
- `rt2800_efuse_detect()` reports whether efuse storage is present, using RT3290-specific efuse control offsets when needed.
- `rt2800_read_eeprom_efuse()` iterates over efuse words and fills `rt2x00dev->eeprom`.
- `rt2800_read_eeprom_nvmem()` reads an `eeprom` nvmem cell, validates its length against `ops->eeprom_size`, and copies it into `rt2x00dev->eeprom`.
- `rt2800_probe_hw()` is the main hardware probe path for this file section: probe RT chip ID, validate/read EEPROM, initialize EEPROM-derived runtime state, configure rfkill GPIO, build hardware mode data, and set capability/requirement flags.
- `rt2800_get_key_seq()` reads TKIP IV/EIV state from hardware for mac80211.
- `rt2800_set_rts_threshold()` updates RTS threshold and toggles RTS-threshold enable bits across protection registers.
- `rt2800_conf_tx()` delegates queue validation to `rt2x00mac_conf_tx()` and mirrors WMM/EDCA queue parameters into hardware registers for the four WMM queues.
- `rt2800_get_tsf()` reads the 64-bit TSF timer from two registers.
- `rt2800_ampdu_action()` handles mac80211 AMPDU state transitions, mostly accepting RX setup, returning immediate TX start, and completing TX stop callbacks.
- `rt2800_get_survey()` returns channel survey timing from `rt2x00dev->chan_survey`, refreshing counters when `idx == 0`.

Important static APIs:

- RFCSR initializers: `rt2800_init_rfcsr_5390()`, `rt2800_init_rfcsr_5392()`, `rt2800_init_rfcsr_5592()`, `rt2800_init_rfcsr_6352()`, and dispatcher `rt2800_init_rfcsr()`.
- RT6352 calibration pipeline: `rt2800_calibration_rt6352()` orchestrates restore/setup, R calibration, TX DC calibration, RX DCOC, bandwidth filter calibration, LOFT/IQ calibration, final RXDCOC/RXIQ calibration, and PA/LNA-specific post-calibration writes.
- Calibration helpers: `rt2800_rf_self_txdc_cal()`, `rt2800_r_calibration()`, `rt2800_rxdcoc_calibration()`, `rt2800_rxiq_calibration()`, `rt2800_loft_iq_calibration()`, `rt2800_bw_filter_calibration()`, plus FFT/sqrt/search helpers.
- EEPROM helpers: `rt2800_validate_eeprom()`, `rt2800_init_eeprom()`, `rt2800_get_txmixer_gain_24g()`, and `rt2800_get_txmixer_gain_5g()`.
- Probe helpers: `rt2800_probe_rt()` and `rt2800_probe_hw_mode()`.

## Control Flow

RF initialization is chip-specific. `rt2800_init_rfcsr()` first diverts 305x SoC devices to `rt2800_init_rfcsr_305x_soc()` from an earlier chunk, then switches on `rt2x00dev->chip.rt` to call per-chip RFCSR setup. The RT539x and RT5592 initializers are mostly fixed register programming with revision, USB, and crystal-clock conditionals. The RT6352 initializer programs central RF, channel, and DC calibration banks, then invokes the RT6352 calibration sequence.

The RT6352 calibration path is stateful and destructive while it runs. Most helpers snapshot BBP, RFCSR, MAC, bypass, and power-pin registers, force TX/RX idle through `MAC_SYS_CTRL` and `rt2800_wait_bbp_rf_ready()`, write temporary loopback/tone/calibration values, poll hardware completion bits, derive correction values, write final calibration coefficients, and restore saved state. `rt2800_loft_iq_calibration()` has two major phases: LOFT DC search across two chains and three ALC indexes, then IQ imbalance search across two chains. Both phases use tone generation plus FFT power measurements to minimize error values.

`rt2800_enable_radio()` is the runtime bring-up sequence. It requires WPDMA readiness and register initialization, waits for BBP/RF readiness, boots firmware through MCU mailbox registers, waits for BBP readiness, initializes BBP/RFCSR, optionally sends USB current calibration on older USB chips, enables MAC TX first, enables WPDMA TX/RX DMA, enables MAC RX, then sends LED config words read from EEPROM.

EEPROM flow starts in `rt2800_probe_hw()`: `rt2800_probe_rt()` reads `MAC_CSR0` or `MAC_CSR0_3290`, maps RT5390 SoC devices to RT6352, and stores chip revision. `rt2800_validate_eeprom()` calls the bus-specific `rt2800_read_eeprom()` wrapper, installs the MAC address, normalizes unset or out-of-range EEPROM fields, writes sanitized values back into the in-memory EEPROM image, and seeds mixer gain fields in driver data. `rt2800_init_eeprom()` identifies the RF chip, antenna defaults, external LNA/PA, hardware radio, Bluetooth coexistence, frequency offset, LED state, and power limit capability.

`rt2800_probe_hw_mode()` maps the RF chip to one of the static channel tables in this chunk, configures mac80211 hardware flags and retry/report settings, builds HT capabilities from TX/RX chain counts, allocates per-channel info and survey arrays, copies EEPROM default powers, and enables VCO recalibration for RF families that need it.

The final mac80211 callbacks are narrow register adapters. They do not perform broad driver state setup, but they depend on the probe and radio-enable paths having initialized `rt2x00dev`, queues, EEPROM-derived channel tables, and survey storage.

## State and Data

Persistent driver state mutated in this chunk includes:

- `rt2x00dev->eeprom`, filled from efuse or nvmem and then sanitized in memory.
- `rt2x00dev->chip.rt`, `chip.rev`, and `chip.rf`, set from hardware and EEPROM.
- `rt2x00dev->default_ant`, including chain counts and selected default antennas.
- `rt2x00dev->freq_offset`, later used by RFCSR initialization.
- `rt2x00dev->cap_flags`, including external LNA/PA, hardware button, Bluetooth coexistence, power limit, HW crypto, link tuning, firmware/DMA/tasklet requirements, watchdog restart support, and VCO recalibration.
- `rt2x00dev->spec`, including channel table pointer, channel count, band mask, HT capabilities, MCS masks, and allocated `channels_info`.
- `rt2x00dev->chan_survey`, allocated in probe and consumed by `rt2800_get_survey()`.
- `struct rt2800_drv_data` calibration fields: `tx_calibration_bw20`, `tx_calibration_bw40`, `rx_calibration_bw20`, `rx_calibration_bw40`, `txmixer_gain_24g`, and `txmixer_gain_5g`.
- mac80211-visible `hw` fields such as retry limits, max rate reporting, wiphy power-save default, and hardware capability flags.

Large static channel tables are defined for RF28xx, RF3xxx, RF3xxx 20 MHz crystal, RF3853, RF5592 20/40 MHz crystal, and RF7620. These tables are selected by `rt2800_probe_hw_mode()` and become the source for mac80211 band/channel registration.

Hardware state is heavily manipulated through MAC registers, BBP registers, banked RFCSR registers, RF channel registers, and RF DC calibration registers. Many writes are hard-coded vendor calibration constants. Several functions save and restore register state locally, but some final writes intentionally persist calibration or RF setup results.

## Dependencies

This chunk depends on local helpers and definitions outside the visible range:

- Register accessors and polling helpers: `rt2800_register_read/write`, locked variants, multiread, `rt2800_regbusy_read()`, `rt2800_wait_wpdma_ready()`, `rt2800_wait_bbp_rf_ready()`, `rt2800_wait_bbp_ready()`, and `rt2800_disable_wpdma()`.
- BBP/RF helpers: `rt2800_bbp_read/write`, `rt2800_bbp_dcoc_read/write`, `rt2800_rfcsr_read/write`, banked/channel/DCCAL variants, `rt2800_rf_init_calibration()`, `rt2800_freq_cal_mode1()`, `rt2800_normal_mode_setup_5xxx()`, and `rt2800_led_open_drain_enable()`.
- EEPROM and field helpers: `rt2800_eeprom_read/write/addr`, `rt2800_read_eeprom()`, `rt2x00_get_field*()`, `rt2x00_set_field*()`, `rt2x00_set_rt()`, `rt2x00_set_rf()`, and chipset/revision predicates.
- Kernel/mac80211 APIs: `nvmem_cell_get/read/put`, `ieee80211_hw_set()`, `SET_IEEE80211_DEV()`, `SET_IEEE80211_PERM_ADDR()`, `ieee80211_stop_tx_ba_cb_irqsafe()`, `mutex_lock()`, `kzalloc_objs()`, `kfree()`, sleeps/delays, and exported-symbol/module macros.
- Constants and structures from headers or earlier code: RF/RT chip IDs, EEPROM offsets/fields, register offsets/fields, capability bits, `struct rf_reg_pair`, `struct rf_channel`, `struct channel_info`, `struct rt2800_drv_data`, `RF_ALC_NUM`, `CHAIN_NUM`, `CHAIN_0`, and `CHAIN_1`.

## Risks and Edge Cases

- The chunk starts mid-function at line 8258, so the setup context for those first RFCSR writes is in the previous chunk.
- Calibration routines contain many magic register constants with limited local documentation. Incorrect ordering or missing restore writes can leave RF/BBP/MAC state inconsistent.
- Several busy waits continue after timeout with only a warning, especially calibration waits. That may allow later calibration math to run on incomplete measurements.
- `rt2800_do_fft_accumulation()` waits while BBP register 159 remains `0x9b` without an explicit iteration limit in this chunk, unlike other calibration loops.
- Calibration math uses signed/unsigned conversions and bounded bit fields. Examples include RXIQ variance calculations, phase/gain imbalance clamping, DC search wraparound with masks, and R-calibration conversion of negative values into `u8`.
- `rt2800_validate_eeprom()` appears to set `EEPROM_EXT_LNA2_A1` when validating the `EEPROM_EXT_LNA2_A2` field, which is a visible copy/paste risk unless intentional due to field aliasing outside this chunk.
- `rt2800_probe_hw_mode()` assumes `spec->channels` is set by the RF switch; unknown or unsupported RF values fail with `-ENODEV`, but RF validation and RF-to-table coverage are split between `rt2800_init_eeprom()` and this function.
- Allocation in `rt2800_probe_hw_mode()` has a two-step failure path; `channels_info` is assigned only after both allocations succeed, and `info` is freed if survey allocation fails.
- `rt2800_get_survey()` indexes `rt2x00dev->chan_survey` before validating `idx` against available bands. It later validates band/channel bounds, but the early pointer calculation relies on callers using valid nonnegative indices.
- `rt2800_conf_tx()` ignores queues with index `>= 4` after library validation because only WMM queues map to these hardware registers.
- `rt2800_ampdu_action()` rejects aggregation for stations with `wcid > WCID_END` to avoid ambiguous TX status reporting; this is a behavior constraint visible to higher layers.

## Unresolved Cross-Chunk References

- The exact function containing lines 8258-8294 begins in the previous chunk; only its final RFCSR/BBP writes and RF rescale sequence are visible here.
- Per-chip RFCSR initializers called by the dispatcher but not defined here include `rt2800_init_rfcsr_305x_soc()`, `rt2800_init_rfcsr_30xx()`, `rt2800_init_rfcsr_3290()`, `rt2800_init_rfcsr_3352()`, `rt2800_init_rfcsr_3390()`, `rt2800_init_rfcsr_3883()`, `rt2800_init_rfcsr_3572()`, `rt2800_init_rfcsr_3593()`, and `rt2800_init_rfcsr_5350()`.
- `rt2800_init_bbp()`, `rt2800_init_registers()`, `rt2800_mcu_request()`, LED initialization helpers, survey update logic, queue library behavior, and core EEPROM read dispatch are outside this chunk.
- Constants defining register fields, chip IDs, EEPROM layout, capability bits, and structures are mostly declared in headers or earlier file sections.
- There is no next chunk dependency after line 12346 for this source file; module metadata closes the file.

