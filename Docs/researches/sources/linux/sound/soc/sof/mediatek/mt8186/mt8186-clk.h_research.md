# Research: sources/linux/sound/soc/sof/mediatek/mt8186/mt8186-clk.h

## Purpose
This header defines MT8186 ADSP clock IDs and declares clock management functions for the MT8186 SOF platform driver.

## Important APIs/Data Structures
`enum adsp_clk_id` defines `CLK_TOP_AUDIODSP`, `CLK_TOP_ADSP_BUS`, and `ADSP_CLK_MAX`. Function declarations are `mt8186_adsp_init_clock()`, `mt8186_adsp_clock_on()`, and `mt8186_adsp_clock_off()`.

## Control Flow
There is no executable control flow. The enum indexes the clock array allocated in `mt8186-clk.c` and stored in `struct adsp_priv`.

## Dependencies
It depends on `struct snd_sof_dev` and the clock names implemented in `mt8186-clk.c`.

## Integration Points
`mt8186.c` includes this header to initialize and toggle clocks during probe, resume, suspend, and remove.

## Risks
Enum order must match `adsp_clks[]`. Any new clock requires updating both the enum and source array.

## Test/Build Signals
Build coverage comes from `mt8186.c` and `mt8186-clk.c`. Runtime coverage is successful clock initialization and power transitions.
