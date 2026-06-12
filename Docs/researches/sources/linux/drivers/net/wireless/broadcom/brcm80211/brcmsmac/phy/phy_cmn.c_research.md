# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_cmn.c

## Purpose

`phy_cmn.c` is the common PHY implementation layer for the Broadcom `brcmsmac` driver. It provides the public `wlc_phy_*` entry points declared in `phy_hal.h`, owns generic PHY object lifetime, and routes PHY-type-specific work through `struct phy_func_ptr` callbacks from `phy_int.h`. The file handles NPHY and LCNPHY selection, common register/table access, channel bookkeeping, transmit power target calculation, noise/RSSI processing, watchdog-driven calibration, radio on/off sequencing, and shared state updates.

The file is not a full PHY implementation by itself. It is the central coordinator between upper MAC/shim code and implementation files such as `phy_lcn.c` and the NPHY implementation referenced through prototypes in `phy_int.h`.

## Important APIs/Data Structures

- `wlc_phy_shared_attach()` allocates and initializes `struct shared_phy` from `struct shared_phy_params`, including device identifiers, board flags, shim pointer, timer intervals, and default antenna diversity.
- `wlc_phy_attach()` allocates `struct brcms_phy`, probes PHY/radio version registers, validates the PHY/radio combination, initializes common defaults, attaches the NPHY or LCNPHY backend, links the instance into `shared_phy::phy_head`, and returns the read-only public view `pubpi_ro`.
- `wlc_phy_detach()` decrements the reference count, frees timers, unlinks the PHY, invokes the backend detach callback, and frees the common object.
- Register helpers `read_phy_reg()`, `write_phy_reg()`, `mod_phy_reg()`, `read_radio_reg()`, `write_radio_reg()`, and radio bitwise helpers centralize D11/radio register access and revision-specific addressing.
- Table helpers `wlc_phy_table_addr()`, `wlc_phy_table_data_write()`, `wlc_phy_read_table()`, and `wlc_phy_write_table()` provide typed 8/16/32-bit PHY table access with BCM43224 rev 1 workarounds.
- Channel APIs include `wlc_phy_chanspec_set()`, `wlc_phy_chanspec_get()`, `wlc_phy_chanspec_radio_set()`, `wlc_phy_bw_state_set()`, `wlc_phy_channel2freq()`, and `wlc_phy_chanspec_band_validch()`.
- Transmit power APIs include `wlc_phy_txpower_set()`, `wlc_phy_txpower_get()`, `wlc_phy_txpower_sromlimit()`, `wlc_phy_txpower_limit_set()`, `wlc_phy_txpower_recalc_target()`, `wlc_phy_txpower_update_shm()`, `wlc_phy_txpower_hw_ctrl_get()`, and `wlc_phy_txpower_get_current()`.
- Runtime health/calibration APIs include `wlc_phy_watchdog()`, `wlc_phy_cal_init()`, `wlc_phy_cal_perical()`, `wlc_phy_noise_sample_intr()`, `wlc_phy_rssi_compute()`, and `wlc_phy_down()`.
- Static data includes `chan_info_all[]`, which maps 2.4 GHz and 5 GHz channels to frequencies, and `ofdm_rate_lookup[]`, used by `wlc_phy_get_ofdm_rate_lookup()`.

The most important data structures are imported from `phy_int.h`: `struct shared_phy`, `struct brcms_phy_pub`, `struct phy_func_ptr`, and `struct brcms_phy`. This file frequently casts from `struct brcms_phy_pub *` back to `struct brcms_phy *` using `container_of(..., pubpi_ro)`.

## Control Flow

Attach starts in `wlc_phy_attach()`. The function reads core flags, rejects unsupported bands, reuses an existing dual-band PHY when appropriate, resets the core, reads the PHY version, normalizes LCNXN as NPHY plus `LCNXN_BASEREV`, validates supported PHY types, powers the analog core on long enough to read the radio ID, then turns the radio off. Common defaults are filled before selecting a backend. NPHY attaches through `wlc_phy_attach_nphy()` and may allocate `phycal_timer`; LCNPHY attaches through `wlc_phy_attach_lcnphy()`, which installs LCN-specific function pointers.

Initialization enters through `wlc_phy_init()`. It guards against recursive initialization, records the requested chanspec, requires the MAC to be stopped and fast clock available, powers analog/radio blocks, adjusts bandwidth if needed, calls `pi->pi_fptr.init`, optionally performs a dummy transmit workaround, updates transmit power shared memory for non-NPHY, and programs RX antenna diversity.

Channel changes flow through `wlc_phy_chanspec_set()`. The common layer writes `M_CURCHANNEL` shared memory, encodes 5 GHz and 40 MHz flags, then calls the backend `chanset` callback. For LCNPHY, that callback is `wlc_phy_chanspec_set_lcnphy()` in `phy_lcn.c`.

Transmit power recalculation is centralized in `wlc_phy_txpower_recalc_target()`. It derives the target 20 MHz control channel, updates environmental limits, combines user target, board/SROM limits, regulatory limits, hardcoded backoff, percentage scaling, and minimum power, then records per-rate `tx_power_target` and `tx_power_offset`. The final hardware-specific programming is delegated through `pi->pi_fptr.txpwrrecalc`.

Watchdog flow increments `shared_phy::now`, requests noise sampling when not scanning or performing radio measurement/platform-test work, clears stale noise state, optionally refreshes software transmit power, and runs periodic PHY calibration. NPHY uses `wlc_phy_cal_perical()` and PAPD calibration; LCNPHY uses `wlc_lcnphy_calib_modes()` for temperature-based power control and watchdog calibration.

Noise sampling has interrupt and polling paths. `wlc_phy_noise_sample_request()` starts ucode background noise sampling through `MCMD_BG_NOISE` or performs synchronous PHY measurements while the MAC is suspended. `wlc_phy_noise_sample_intr()` reads shared memory results, computes dB values, applies PHY-specific offsets, and completes pending monitor/external requests through `wlc_phy_noise_cb()`.

## Dependencies

This file includes Linux kernel utilities (`kernel.h`, `delay.h`, `bitops.h`), Broadcom core and D11 definitions (`brcm_hw_ids.h`, `chipcommon.h`, `aiutils.h`, `d11.h`), the PHY shim, and local PHY headers (`phy_hal.h`, `phy_int.h`, `phy_radio.h`, `phy_lcn.h`, `phyreg_n.h`).

It depends heavily on external helper families:

- BCMA/D11 register access through `bcma_read16/read32/write16/write32`, `bcma_aread32`, `bcma_set32`, and `D11REGOFFS`.
- Shim/MAC operations through `wlapi_*`, including MAC suspend/resume, shared-memory access, template RAM writes, timers, bandwidth changes, and MHF updates.
- PHY-type-specific functions declared in `phy_int.h`, especially NPHY helpers and LCNPHY helpers.
- Wireless chanspec/rate/boardflag macros from included Broadcom headers.

## Integration Points

The upper driver integrates through the `phy_hal.h` public functions implemented here. The attach path bridges from bus/core discovery to PHY-specific backends. `struct phy_func_ptr` is the main inversion point: backend files install callbacks for init, calibration init, channel set, transmit power recalculation, IQ/LO control, radio LOFT access, carrier suppression, signal power, and detach.

Shared memory writes such as `M_CURCHANNEL`, `M_TXPWR_*`, `M_OFDM_OFFSET`, `M_PWRIND_MAP*`, and `M_JSSI_*` integrate with D11 microcode. Antenna diversity and hardware power-control flags integrate through MHF bits. Timer callbacks integrate with `wlapi_init_timer()` for NPHY multi-phase calibration.

LCN-specific integration is explicit in several places: LCN radio power on/off register programming, LCN transmit-power target update routing, LCN temperature/vbat reads, LCN RSSI offset tables, LCN TSSI reads, and LCN watchdog calibration mode calls.

## Risks

- `wlc_phy_init()` sets `init_in_progress` before several early `return` paths. If one of those guards returns, the flag is not cleared, which can suppress future initialization attempts.
- Register access helpers and radio addressing logic are tightly coupled to radio IDs and PHY revisions. A wrong `VALID_RADIO()` result or revision macro can direct reads/writes to the wrong address space.
- Transmit power calculations combine units in quarter-dBm, raw SROM limits, regulatory limits, environmental limits, and offsets. Off-by-one rate mapping errors can affect regulatory compliance or link quality.
- Several routines suspend the MAC around register operations. Missing suspend coverage, or failing to resume after an unusual path, can cause runtime failures.
- Noise and calibration code uses fixed timeouts and shared state bits. Stale `phynoise_state` or timer races can suppress monitoring updates.
- Detach supports only head or second-node removal in `phy_head`, which is adequate only if the list is constrained as expected.
- `wlc_phy_ldpc_override_set()` and `wlc_phy_cal_txpower_recalc_sw()` are stubs, so callers expecting effective behavior will not get it from this common layer.

## Test/Build Signals

Build coverage should compile this file with the surrounding `brcmsmac` PHY objects so all NPHY and LCNPHY prototypes resolve. Useful build signals are missing-symbol failures for backend callbacks, type mismatches in `struct tx_power` guarded by the `WL_TX_POWER_RATES != TXP_NUM_RATES` preprocessor check, and register macro availability from D11/BCMA headers.

Runtime signals include successful attach on supported NPHY/LCNPHY radio IDs, clean `wlc_phy_init()` with the MAC stopped and fast clock enabled, channel changes updating `M_CURCHANNEL`, transmit power limit changes causing shared-memory updates without MAC state leaks, watchdog noise samples clearing `phynoise_state`, and LCN/NPHY calibration paths running only outside scan/association/measurement holds.
