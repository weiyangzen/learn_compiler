# Research: sources/linux/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.h

## Purpose

`intel_snps_hdmi_pll.h` declares the HDMI PLL computation API for Synopsys PHY support. It keeps the algorithm implementation private while allowing other display PHY code to request MPLLB or C10 PLL state for a given HDMI pixel clock.

## Important APIs/data structures

- `intel_snps_hdmi_pll_compute_mpllb(struct intel_mpllb_state *pll_state, u64 pixel_clock)` computes register fields for an MPLLB-backed SNPS PHY.
- `intel_snps_hdmi_pll_compute_c10pll(struct intel_c10pll_state *pll_state, u64 pixel_clock)` computes the C10 PLL byte-array state.
- `struct intel_mpllb_state` and `struct intel_c10pll_state` are forward-declared to keep the header lightweight.

## Control flow

There is no executable control flow in the header. Consumers include it, allocate or reference a PLL state object, and call the appropriate compute function before programming the corresponding PHY/PLL hardware.

## Dependencies

The only direct include is `<linux/types.h>` for `u64`. PLL state structures are intentionally forward-declared rather than defined here.

## Integration points

The header is included by SNPS PHY modeset code and any C10 PHY code that needs HDMI TMDS PLL state generation. It bridges the algorithmic compute file with register programming code while avoiding circular inclusion of full display state headers.

## Risks

- The API does not return an error code; callers must ensure `pixel_clock` is in a supported HDMI range before calling.
- The units are implicit from implementation usage: `pixel_clock` is expected in kHz-like display clock units that the implementation scales by 10000 for TMDS data rate.
- Because the state pointers are output-only by convention, callers should pass initialized storage that is not shared with active hardware state unless they intend to overwrite it.

## Test/build signals

Compilation should verify that callers can include this header without requiring full PLL structure definitions until function bodies are compiled. Runtime validation comes from successful PLL programming/lock when the computed state is consumed by SNPS or C10 PHY enable paths.
