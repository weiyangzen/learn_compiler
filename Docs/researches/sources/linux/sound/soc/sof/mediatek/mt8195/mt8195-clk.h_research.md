# Research: sources/linux/sound/soc/sof/mediatek/mt8195/mt8195-clk.h

## Purpose
This header defines MT8195 ADSP clock IDs and declares clock management functions used by the MT8195 SOF driver.

## Important APIs/Data Structures
`enum adsp_clk_id` defines six clock indexes and `ADSP_CLK_MAX`. Declarations are `mt8195_adsp_init_clock()`, `adsp_clock_on()`, and `adsp_clock_off()`.

## Control Flow
No executable control flow exists. The enum indexes the clock array in `struct adsp_priv`.

## Dependencies
It depends on `struct snd_sof_dev` and implementation in `mt8195-clk.c`.

## Integration Points
`mt8195.c` includes this header for probe, suspend, resume, remove, and error cleanup clock control.

## Risks
Enum order must match the implementation's `adsp_clks[]`. Adding or removing clocks requires coordinated device tree and source changes.

## Test/Build Signals
Build coverage is from `mt8195.c` and `mt8195-clk.c`; runtime coverage is successful clock initialization and stable power transitions.
