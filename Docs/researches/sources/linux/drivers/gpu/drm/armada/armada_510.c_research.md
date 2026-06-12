# Research: sources/linux/drivers/gpu/drm/armada/armada_510.c

## Purpose
Provides Armada 510/Dove-specific CRTC variant operations: clock discovery, register initialization, pixel clock selection, and enable/disable hooks.

## Important APIs/Data Structures
- `struct armada510_variant_data` stores four candidate clocks and the selected clock.
- `armada510_crtc_init()` acquires clocks and initializes hardware watermarks/SPU settings.
- `armada510_crtc_compute_clock()` selects a suitable source/divider and optionally programs it.
- `armada510_ops` exposes the variant implementation through `struct armada_variant`.

## Control Flow
Variant init allocates private data, finds named clocks from OF or a legacy default, lowers DMA watermark, disables SRAM wait, and initializes the advanced hardware cursor register. Clock computation calls the shared `armada_crtc_select_clock()` with Armada 510 timing tolerances. In validation mode it only tests whether a mode is supportable; in programming mode it sets the chosen clock rate, builds the SCLK register value, records the selected clock, and swaps it into `dcrtc->clk`. Disable unprepares the active clock, and enable prepares the selected clock when reactivating the CRTC.

## Dependencies
- Linux clock and OF property APIs.
- Armada CRTC and hardware register definitions.
- Shared clock selector in `armada_crtc.c`.

## Integration Points
- Referenced by OF and platform IDs in `armada_crtc.c`.
- `armada_drm_crtc_mode_fixup()` calls `compute_clock(..., NULL)` for validation.
- `armada_drm_crtc_mode_set_nofb()` calls `compute_clock(..., &sclk)` for real programming.

## Risks
- Clock-name parsing is strict; missing clocks may defer or fail probe.
- The clock selector tolerance is tuned for HDMI, so unusual panels may be rejected.
- Clock swapping relies on the old clock being disabled after selection; mishandling can leak prepared clocks.

## Test/Build Signals
- Probe should find at least one usable external, PLL, or AXI clock.
- Mode validation failures appear as unsupported pixel clocks.
- Register/debugfs inspection can confirm SCLK divisor and SPU advanced cursor bits.
