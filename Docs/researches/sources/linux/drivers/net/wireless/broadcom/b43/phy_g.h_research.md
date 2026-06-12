# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_g.h

## Purpose
`phy_g.h` is the public interface and state definition for the b43 G-PHY implementation. It maps CCK and extended G-PHY registers, defines G-PHY table addressing helpers, declares exported G-PHY helper functions, and provides the persistent `struct b43_phy_g` state consumed by `phy_g.c` and the common b43 PHY core.

## Important APIs/data structures
The header defines register macros such as `B43_PHY_VERSION_CCK`, `B43_PHY_CCKBBANDCFG`, `B43_PHY_GTABCTL`, `B43_PHY_GTABDATA`, `B43_PHY_RFOVER`, `B43_PHY_RFOVERVAL`, `B43_PHY_ANALOGOVER`, and `B43_PHY_ANALOGOVERVAL`. It declares `b43_gtab_read()`, `b43_gtab_write()`, `b43_gphy_set_baseband_attenuation()`, `b43_gphy_channel_switch()`, `b43_generate_dyn_tssi2dbm_tab()`, and `extern const struct b43_phy_operations b43_phyops_g`. Key data structures are `struct b43_rfatt`, `struct b43_rfatt_list`, `struct b43_bbatt`, `struct b43_bbatt_list`, and `struct b43_phy_g`. Inline comparators define equality for attenuation states.

## Control flow
This header has no executable control flow beyond inline comparisons and capability macros. At runtime, `phy_g.c` fills `struct b43_phy_g` during allocation and preparation, then the common core reaches the implementation through `b43_phyops_g`. Register and table macros are used throughout initialization, power control, NRSSI calibration, RF kill, and channel switching paths.

## Dependencies
`phy_g.h` includes `phy_a.h` because OFDM PHY register definitions are shared with A-PHY. It relies on common b43 types including `struct b43_wldev`, `struct b43_phy_operations`, and `struct b43_txpower_lo_control`. It also uses register-address helper macros such as `B43_PHY_CCK()`, `B43_PHY_EXTG()`, and OFDM definitions provided by the included PHY headers.

## Integration points
The common b43 core includes this header to see `b43_phyops_g`. `phy_g.c` uses the register constants and state fields as its primary contract. LO support code uses the forward-declared LO-control pointer stored in `struct b43_phy_g`. Shared channel, attenuation, TX power, NRSSI, and interference mitigation state is exposed here so operation callbacks can coordinate across initialization, periodic work, and power adjustment.

## Risks
Register constants and bit masks are hardware contracts; incorrect values can silently corrupt PHY/radio sequencing. The `interfstack` is a fixed-size encoded stack with a FIXME noting that it should become a real data structure, so save/restore users must stay within `B43_INTERFSTACK_SIZE`. `struct b43_phy_g` mixes owned pointers, static-table pointers, and cached hardware state; initialization must preserve or reset the right fields to avoid leaks or stale calibration. Capability macros such as `has_tx_magnification()` and `has_loopback_gain()` are revision-sensitive.

## Test/build signals
Compile signals include successful inclusion by `phy_g.c` and any common b43 code referencing `b43_phyops_g`, attenuation structs, or register macros. Runtime signals are indirect: G-PHY init should read/write the expected registers, attenuation comparisons should avoid redundant LO work, and free paths should release dynamic TSSI tables only when `dyn_tssi_tbl` is true.
