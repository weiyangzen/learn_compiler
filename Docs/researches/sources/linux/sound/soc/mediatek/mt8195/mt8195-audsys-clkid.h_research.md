# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-audsys-clkid.h

## Purpose
- Defines the local enum IDs for MT8195 audsys clock gates.
- Supplies the array size sentinel `CLK_AUD_NR_CLK` used by the gate table and private lookup storage.

## Important APIs/Data Structures
- The anonymous enum lists gate IDs for AFE core clocks, tuners, DAC/ADC paths, ADDA6, I2S/TDM/HDMI paths, ASRCs, PCMIF, A1/A2/A3/A4 system clocks, MEMIF DL/UL gates, and GASRC0 through GASRC19.
- `CLK_AUD_NR_CLK` is the terminal count used to size `aud_clks[]` and `afe_priv->lookup`.

## Control Flow
- This file has no runtime control flow; it is a compile-time ID contract.
- The ID order determines array indexing in the audsys clock implementation.

## Dependencies
- Used by `mt8195-audsys-clk.c` to assign IDs to `struct afe_gate` entries.
- The IDs are also expected to align with MT8195 private clock arrays used by AFE clock helpers and DAI code.

## Integration Points
- Connects readable clock IDs such as `CLK_AUD_MEMIF_DL2` or `CLK_AUD_TDM_OUT` to concrete gate descriptors.
- Supports DAPM clock supplies indirectly by giving the audsys clock implementation a stable indexed table size.

## Risks
- Reordering enum values without updating every parallel clock array can make callers enable the wrong hardware gate.
- Adding a new clock before `CLK_AUD_NR_CLK` requires a matching `aud_clks[]` descriptor and any private clock-array updates.
- The enum is local to this driver area rather than a device-tree ABI, so it is easy to change accidentally during refactors.

## Test/Build Signals
- Build success verifies all enum names referenced by `mt8195-audsys-clk.c` still exist.
- Runtime clock coverage should be checked by exercising all DAI routes that request audsys gates from DAPM or AFE clock helpers.
