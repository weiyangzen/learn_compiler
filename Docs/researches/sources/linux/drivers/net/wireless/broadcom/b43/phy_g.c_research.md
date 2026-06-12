# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_g.c

## Purpose
`phy_g.c` implements the b43 IEEE 802.11g PHY backend. It owns G-PHY radio/PHY initialization, channel programming for 2.4 GHz channels 1-14, local oscillator setup through the LO helper layer, NRSSI calibration, interference mitigation, TX-power estimation and adjustment, antenna selection, radio read/write operations, and the exported `b43_phyops_g` operation table used by the common b43 core.

## Important APIs/data structures
The file exports `b43_gphy_set_baseband_attenuation()`, `b43_gphy_channel_switch()`, `b43_generate_dyn_tssi2dbm_tab()`, and `b43_phyops_g`. The main persistent state is `struct b43_phy_g` from `phy_g.h`, especially attenuation state, TSSI tables, LO control, NRSSI data, radio-off context, and interference mitigation state. Internal helpers include attenuation-list generators, `b43_set_txpower_g()`, NRSSI slope/threshold routines, `b43_radio_init2050()`, `b43_phy_initb5()`, `b43_phy_initb6()`, `b43_phy_initg()`, default attenuation selectors, ACI scan/detect helpers, and TX-power recalc/adjust callbacks.

## Control flow
Allocation creates `struct b43_phy_g`, allocates the nested LO-control object, and initializes the TSSI-to-dBm table from SPROM PA coefficients or a built-in table. `prepare_structs` preserves allocation-time pointers, clears runtime state, seeds NRSSI and LO defaults, and resets cached OFDM-table state. `prepare_hardware` chooses default baseband/radio attenuation, TX control bits, and allowed attenuation lists; rev 1 temporarily resets with G mode disabled before normal init. `init` enters `b43_phy_initg()`, which selects rev-specific B-PHY init, optionally runs A-PHY/G-mode setup, calculates loopback gain, initializes the 2050 radio, initializes LO control, refreshes NRSSI calibration, and initializes power control. Channel switching calls `b43_gphy_channel_switch()`, optionally runs the synthetic PU workaround, writes the channel code to MMIO, and handles channel-14 host flags. Periodic work performs LO maintenance, optional ACI logic, NRSSI recalibration, and radio rev 8 VCO channel toggling.

## Dependencies
The implementation depends on `b43.h`, `phy_g.h`, `phy_common.h`, `lo.h`, `main.h`, and `wa.h`, plus Linux `bitrev` and allocation helpers. It calls common b43 MMIO, PHY, radio, SHM, host-flag, MAC suspend/enable, debug, and lock APIs. It uses SPROM board, country, power, and PA fields through `dev->dev->bus_sprom`, and depends on LO routines such as `b43_lo_g_init()`, `b43_lo_g_adjust()`, `b43_lo_g_cleanup()`, and `b43_lo_g_maintenance_work()`.

## Integration points
`b43_phyops_g` integrates this file into the common PHY dispatch path with allocation/free, hardware preparation, init/exit, PHY/radio read-write, RF kill, channel switch, antenna control, interference mitigation, TX-power recalc/adjust, and periodic callbacks. The file also feeds shared TX power state into SHM and hardware registers, exposes dynamic TSSI table generation for other code, and shares register definitions/state layout through `phy_g.h`.

## Risks
The file is hardware-sequencing dense and revision-specific; small register-mask mistakes can break older radios. Several comments mark uncertain behavior or TODO/FIXME areas, including NRSSI reset interpretation, interference mitigation automation, and rev-specific workarounds. Dynamic TSSI table allocation must stay paired with `dyn_tssi_tbl` cleanup. TX-power calculations mix Q5.2 units, SPROM limits, attenuation ranges, and radio-revision special cases, so off-by-one or sign mistakes can over- or under-drive hardware. Radio-off context must only be restored when valid.

## Test/build signals
Build coverage should compile `phy_g.c` with the surrounding b43 driver and catch missing register/API declarations. Runtime signals are successful G-PHY allocation/init, channel changes on channels 1-14, no timeout/error logs during calibration, stable RF kill off/on restore, successful association, and TX power recalc returning `B43_TXPWR_RES_NEED_ADJUST` only when deltas are meaningful. Debug categories for transmit power and b43 warnings are useful because many failures only surface as hardware log messages.
