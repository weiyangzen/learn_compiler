# Research: sources/linux/drivers/pwm/pwm-mtk-disp.c

## Purpose
MediaTek display PWM driver for backlight/display-related PWM blocks. It exposes one channel with SoC-specific register offsets, commit behavior, and debug/double-buffer controls.

## Important APIs/Data Structures
- `struct mtk_pwm_data` describes enable mask, CON0/CON1 offsets, optional commit register/mask, and optional BLS debug register/mask.
- `struct mtk_disp_pwm` stores SoC data, main/mm clocks, MMIO base, and cached enabled flag.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe allocates one PWM, selects OF match data, maps MMIO, gets `main` and `mm` clocks, sets ops, and registers. Apply rejects inverted polarity, disables immediately if requested, enables clocks as needed, calculates a clock divider and period/high-width fields, applies SoC-specific BLS/debug setup, writes CON0/CON1, toggles commit on SoCs requiring it, sets enable, and caches enabled state. get_state enables both clocks, applies debug setup when needed, reads enable/CON0/CON1, reconstructs period/duty, reports normal polarity, and disables clocks.

## Dependencies
Depends on OF compatibles for MT2701/MT6595/MT8173/MT8183, platform MMIO, two clocks, and PWM core.

## Integration Points
Typically consumed by display/backlight code. Some SoCs require manual commit or disabling double buffering through BLS debug registers.

## Risks
Only normal polarity is supported. Divider/period field limits can reject requested periods. Clock enable bookkeeping depends on cached `enabled`; failed apply paths must drop clocks if the PWM was previously disabled. get_state briefly enables display clocks, which can interact with display power domains.

## Test/Build Signals
Build with MediaTek display clock support and PWM core. Runtime tests should cover each SoC data variant, commit pulse behavior, BLS debug setup, divider overflow, disable path clock balance, and get_state conversion accuracy.
