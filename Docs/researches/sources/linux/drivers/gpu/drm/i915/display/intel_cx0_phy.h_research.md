# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cx0_phy.h

## Purpose
This header declares the public CX0 PHY and PLL interface used by i915 display code. It exposes message-bus access, PLL state calculation/readout/enable/disable, Thunderbolt clock control, lane power sequencing, signal-level programming, link-rate helpers, and validation hooks without exposing the implementation tables.

## Important APIs and Data Structures
- Message-bus and PHY access declarations include `intel_cx0_read()`, `intel_cx0_write()`, `intel_cx0_rmw()`, `intel_cx0_wait_for_ack()`, `intel_cx0_bus_reset()`, and `intel_cx0_clear_response_ready_flag()`.
- PLL declarations include `intel_cx0pll_calc_state()`, `intel_cx0pll_readout_hw_state()`, `intel_cx0pll_calc_port_clock()`, `intel_cx0pll_dump_hw_state()`, `intel_cx0pll_compare_hw_state()`, `intel_mtl_pll_enable()`, `intel_mtl_pll_disable()`, `intel_mtl_port_pll_type()`, and TBT PLL helpers.
- PHY/lane/power declarations include `intel_cx0_phy_set_signal_levels()`, `intel_cx0_powerdown_change_sequence()`, `intel_cx0_setup_powerdown()`, `intel_readout_lane_count()`, `intel_lnl_mac_transmit_lfps()`, and `intel_cx0_pll_power_save_wa()`.
- `MB_WRITE_COMMITTED` and `MB_WRITE_UNCOMMITTED` document the boolean protocol used by CX0 writes.
- The file forward-declares all referenced i915/DRM types, including `struct intel_encoder`, `struct intel_crtc_state`, `struct intel_dpll_hw_state`, and `struct intel_cx0pll_state`.

## Control Flow
- This header has no executable logic.
- Modeset code calculates PLL state, enables or disables PLLs, and may later read out and compare hardware state through the declared APIs.
- Low-level code can use the message-bus accessors when it needs targeted PHY register reads, writes, or read-modify-write updates.

## Dependencies
- Includes only `<linux/types.h>` for fixed-width integer and boolean types.
- The implementation depends on CX0 register definitions, Type-C helpers, DPLL state, DP/HDMI helpers, and display power/PSR code.

## Integration Points
- DPLL and encoder code include this header to interact with Meteor Lake/Lunar Lake/Panther Lake-style CX0 PLLs.
- Link training and signal-level paths use the PHY-level APIs.
- Debug and verification paths use dump/compare/verify helpers.
- Thunderbolt alt-mode display paths use the dedicated TBT PLL clock functions.

## Risks
- The header declares `intel_mtl_pll_disable_clock()` twice; duplicate prototypes are harmless in C but should be cleaned up if this interface is touched.
- Several functions require specific power/PSR sequencing in the implementation, so callers should prefer high-level APIs rather than raw reads/writes unless they already hold the correct context.
- `intel_cx0_read()` accepts a lane mask but expects a single lane in the implementation; callers must not pass both lanes for reads.
- Boolean committed/uncommitted write mode is easy to misuse because it is represented as a plain `bool`.

## Test and Build Signals
- Build signal is successful inclusion by DPLL, encoder, link-training, and debug code without needing implementation-private structures.
- Link signal is that every prototype is defined by `intel_cx0_phy.c`.
- Runtime validation follows the `.c` file: PLL calc/readout/enable/disable, TBT clocking, message-bus error handling, and signal-level programming.
