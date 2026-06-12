# Research: sources/linux/drivers/gpu/drm/vc4/vc4_hdmi_phy.c

## Purpose

This file programs the HDMI transmitter PHY for VC4, VC5, and VC6 hardware generations. It contains the generation-specific reset, power, PLL, resistor, current, pre-emphasis, lane-map, and random-number-generator controls needed before the HDMI encoder can transmit TMDS data at the mode's character rate.

## Important APIs/Data Structures

- Public entry points are `vc4_hdmi_phy_init()`, `vc4_hdmi_phy_disable()`, `vc4_hdmi_phy_rng_enable()`, `vc4_hdmi_phy_rng_disable()`, `vc5_hdmi_phy_init()`, `vc5_hdmi_phy_disable()`, `vc5_hdmi_phy_rng_enable()`, `vc5_hdmi_phy_rng_disable()`, `vc6_hdmi_phy_init()`, and `vc6_hdmi_phy_disable()`.
- VC5 uses `struct phy_lane_settings` and `struct phy_settings` with the `vc5_hdmi_phy_settings[]` table to select pre-emphasis, main drive, resistor selection, and termination settings by TMDS rate.
- VC6 uses `struct vc6_phy_lane_settings`, `struct vc6_phy_settings`, and `vc6_hdmi_phy_settings[]` to select per-lane current source, termination, slew, FFE, LDMOS bias, and tap-current controls by TMDS rate.
- Helper functions compute PLL parameters: `phy_get_vco_freq()`, `vc6_phy_get_vco_freq()`, `phy_get_rm_offset()`, `phy_get_cp_current()`, and `phy_get_vco_gain()`.
- `variant->phy_lane_mapping` maps logical HDMI channels to physical PHY lanes, allowing HDMI0 and HDMI1 variants to differ without duplicating the full PHY setup logic.
- Register programming uses `HDMI_READ()`/`HDMI_WRITE()` from `vc4_hdmi_regs.h`; all exported routines take `struct vc4_hdmi *` and most take the current `struct drm_connector_state *`.

## Control Flow

- The KMS enable path in `vc4_hdmi_encoder_pre_crtc_configure()` calls the variant's `phy_init()` after clocks and runtime PM are active and before timing setup.
- VC4 init is simple: it deasserts PHY reset bits under `hw_lock`. VC4 disable asserts reset. VC4 RNG enable/disable toggles the RNG power-down bit in `HDMI_TX_PHY_CTL_0`.
- VC5 init computes VCO frequency/divider/selector from `conn_state->hdmi.tmds_char_rate`, locks `hw_lock`, resets the PHY, powers down RNG, releases lane resets, configures the rate manager, calibration thresholds, RM offset, clock divider, PLL controls, TMDS word selection, loop filter/current controls, per-lane amplitude/resistance/termination, channel swap, and finally toggles PLL reset bits. VC5 disable calls the VC5 reset helper. VC5 RNG enable/disable toggles the RNG power-down bit in `HDMI_TX_PHY_POWERDOWN_CTL`.
- VC6 init computes a VCO divider targeting the 8-12 GHz VCO range, locks `hw_lock`, resets the PHY, writes a set of PLL miscellaneous calibration constants, selects the 54 MHz CMOS reference, programs RM offset and VCO divider, writes per-lane current/termination/FFE settings into `HDMI_TX_PHY_CTL_0/1/2/CK`, selects the TMDS word mode, powers up bandgap/LDO/bias/TX lanes, powers up the PLL, and toggles PLL reset. VC6 disable is currently an empty function.

## Dependencies

- `vc4_hdmi.h` supplies `struct vc4_hdmi`, connector state, and variant lane mapping.
- `vc4_hdmi_regs.h` supplies register IDs and inline accessors.
- `vc4_regs.h` supplies bitfield helpers such as `VC4_SET_FIELD()` and `VC4_MASK()`.
- The code depends on Linux kernel integer division helpers such as `do_div()` and standard locking primitives used by callers and `HDMI_WRITE()`.

## Integration Points

- `vc4_hdmi.c` selects these functions in the SoC variant tables and invokes them during HDMI encoder power-up, power-down, and audio RNG transitions.
- The register maps in `vc4_hdmi_regs.h` must include the PHY, RM, and related fields used here for each variant.
- Clock rates selected by `vc4_hdmi.c` and mode validation determine the `tmds_char_rate` that drives table selection and PLL calculations.
- Audio startup/shutdown calls the RNG hooks for VC4/VC5 variants so the PHY can provide the hardware randomization behavior expected by the audio path.

## Risks

- This is low-level analog PHY programming. Small table or bitfield mistakes can cause mode-specific link failure, eye-pattern issues, excessive EMI, or no output.
- VC5 and VC6 table fallback uses the highest-rate settings when the requested TMDS rate exceeds the table max. That avoids a null setting but may not be electrically valid for unsupported rates.
- Lane mapping is variant-sensitive. BCM2711 HDMI1 has a different mapping than HDMI0; using the wrong mapping can swap TMDS lanes.
- All register writes require `hw_lock` and active runtime PM. The accessors warn/fail if the HDMI device is suspended or if a unit test accidentally touches hardware.
- VC6 `vc6_hdmi_phy_disable()` is empty, so VC6 power-down currently relies on higher-level video blanking, clocks, and reset behavior rather than this hook actively disabling PHY blocks.
- PLL formulas assume the 54 MHz oscillator reference and specific VCO target ranges. Changes to reference clocks or new hardware revisions require careful recalibration.

## Test/Build Signals

- Build signal: all public PHY functions must match the prototypes in `vc4_hdmi.h` and be linkable from `vc4_hdmi.c` variant tables.
- Modeset signal: HDMI output should light reliably across low, mid, high, and HDMI 2.0 TMDS rates, including rates around table boundaries such as 50 MHz, 75 MHz, 165 MHz, 250 MHz, 340 MHz, 450 MHz, and 600 MHz.
- Variant signal: both HDMI0 and HDMI1 should work on BCM2711/BCM2712, proving lane mapping and register maps are correct.
- Power signal: repeated enable/disable cycles should not leave stale PHY reset or PLL state; VC6 deserves special attention because its disable hook is empty.
- Debug signal: HDMI register debugfs dumps can confirm programmed PLL, RM, PHY control, word-select, and reset registers during active modes.
