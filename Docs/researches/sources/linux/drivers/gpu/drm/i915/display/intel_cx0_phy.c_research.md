# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cx0_phy.c

## Purpose
This file implements CX0 PHY and PLL handling for newer i915 display platforms. It manages C10/C20 PHY message-bus transactions, signal-level programming, PLL state calculation/readout/dump/compare, C10/C20 PLL programming, port clock control, lane reset and powerdown sequencing, Thunderbolt clock paths, HDMI/DP/eDP rate handling, LFPS control for AUX-less ALPM, and PLL table verification.

## Important APIs and Data Structures
- Public PHY/message-bus APIs include `intel_encoder_is_c10phy()`, `intel_cx0_read()`, `intel_cx0_write()`, `intel_cx0_rmw()`, `intel_cx0_wait_for_ack()`, `intel_cx0_bus_reset()`, and `intel_cx0_clear_response_ready_flag()`.
- Public PLL APIs include `intel_cx0pll_calc_state()`, `intel_cx0pll_readout_hw_state()`, `intel_cx0pll_calc_port_clock()`, `intel_cx0pll_dump_hw_state()`, `intel_cx0pll_compare_hw_state()`, `intel_mtl_pll_enable()`, `intel_mtl_pll_disable()`, `intel_mtl_pll_enable_clock()`, `intel_mtl_pll_disable_clock()`, `intel_mtl_port_pll_type()`, and Thunderbolt-specific helpers.
- Power and lane APIs include `intel_cx0_phy_set_signal_levels()`, `intel_cx0_powerdown_change_sequence()`, `intel_cx0_setup_powerdown()`, `intel_readout_lane_count()`, `intel_lnl_mac_transmit_lfps()`, and `intel_cx0_pll_power_save_wa()`.
- Key data structures are `struct intel_cx0pll_state`, `struct intel_c10pll_state`, `struct intel_c20pll_state`, `struct intel_c20pll_vdr_state`, `struct intel_cx0pll_params`, `struct intel_encoder`, `struct intel_crtc_state`, and `struct intel_dpll_hw_state`.
- Static PLL parameter tables cover C10 DP/eDP/HDMI and C20 DP/eDP/HDMI rates for MTL, Xe2 HPD, and Xe3 LPD variants.

## Control Flow
- Message-bus transactions start with `intel_cx0_phy_transaction_begin()`, which pauses PSR, gets `POWER_DOMAIN_DC_OFF`, and programs the message-bus timer; they end by resuming PSR and dropping the wakeref.
- Reads/writes wait for no pending transaction, clear response flags, issue message-bus commands, wait for ACK or completion, reset on timeout/error, and retry up to three times.
- Signal-level programming skips TBT alt mode, determines display-owned lanes, begins a transaction, optionally opens C10 VDR access, writes vboost/termination and per-lane pre-cursor/vswing/post-cursor override values, enables overrides, commits C10 config, and ends the transaction.
- PLL state calculation selects C10 or C20 by PHY type. C10 uses DP/eDP/HDMI tables or falls back to SNPS HDMI computation; C20 uses platform/link-specific tables and can compute HDMI TMDS PLL values when no table matches.
- PLL enable programs port clock control, resets PHY lanes, moves lanes to ready state, programs C10 or C20 PLL registers, enables/disables TX lanes, writes `DDI_CLK_VALFREQ`, requests PCLK PLL, waits for lock, and applies a C10 HDMI powerdown toggle workaround when needed.
- PLL disable moves lanes to a disable state, clears PLL/refclk requests, zeroes `DDI_CLK_VALFREQ`, waits for ACK clear, and gates clocks.
- Readout checks whether the PLL is enabled, then reads either C10 VDR registers or C20 SRAM context/VDR state and lane count inside a transaction.
- Verification walks all known PLL tables and warns when recomputed clocks differ too much from precomputed table rates.

## Dependencies
- Uses kernel math/log helpers, DRM debug printing, PCI host-bridge probing, and many i915 display subsystems.
- Depends on `intel_cx0_phy_regs.h` for CX0 message-bus, port clock, powerdown, C10 VDR, C20 SRAM, and PLL bitfields.
- Integrates with ALPM, DDI buffer translations, display register access, DPLL, HDMI, DP, LT PHY, panel SSC, PSR, SNPS HDMI PLL computation, and Type-C mode helpers.

## Integration Points
- Shared DPLL/display modeset code calls the calc/readout/compare/dump/enable/disable functions through MTL/CX0 PLL paths.
- Type-C ownership and alt-mode helpers determine whether one or both PHY lanes are display-owned and whether TBT clock programming replaces normal PLL enablement.
- DP/eDP/HDMI encoder state supplies port clock, lane count, buffer-transmission levels, SSC policy, and link protocol.
- Power-management paths call the DISPLAY_VER 30 power-saving workaround for disabled dedicated C10 PHYs.
- Link retraining can call `intel_lnl_mac_transmit_lfps()` when AUX-less ALPM requires LFPS transmission.

## Risks
- Message-bus sequencing is timing-sensitive; missed ACKs trigger resets and repeated failures are logged only once in some paths.
- PSR and DC5/6 must be disabled during CX0 message-bus access; skipping the transaction wrapper risks unreliable PHY access.
- Lane ownership in DP-alt mode is subtle: pin assignment can leave one lane owned by USB, and programming the wrong lane can break coexistence.
- C10/C20 table selection depends on platform generation, eDP Type-C support, output type, link rate, HDMI FRL/TMDS distinction, and SSC policy.
- PLL enable/disable order is hardware-prescribed; changing clock request, powerdown, reset, or DDI frequency ordering can cause lock failures or higher idle power.
- Some platform detection uses host bridge IDs and display-version checks, so new SKUs may need table and conditional updates.

## Test and Build Signals
- Build signal is successful compilation against CX0 register definitions and all referenced display platform helpers.
- PLL table verification can be exercised through `intel_cx0pll_verify_plls()` and should produce no clock-difference warnings for valid tables.
- Runtime validation should cover C10 and C20 DP/eDP/HDMI modes, HDMI TMDS table fallback computation, TBT alt-mode clocks, DP-alt one-lane ownership, lane reversal, SSC-enabled panel paths, and PLL readout/compare after modeset.
- Failure-path signals include message-bus timeout/error debug logs, bus reset logs, PLL lock/unlock warnings, and powerdown-state warnings.
