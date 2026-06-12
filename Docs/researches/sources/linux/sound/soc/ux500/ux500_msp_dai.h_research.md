# Research: sources/linux/sound/soc/ux500/ux500_msp_dai.h

## Purpose

`ux500_msp_dai.h` defines the shared DAI-layer constants and driver-data structure for the Ux500 MSP ASoC driver. It bridges machine-driver DAI settings with low-level MSP I2S register programming.

## Important APIs/Data Structures

- `UX500_NBR_OF_DAI`, `UX500_I2S_RATES`, `UX500_I2S_FORMATS`, and channel min/max macros describe DAI limits.
- `FRAME_PER_*` constants provide frame-period values for specific slot counts and sample rates.
- `UX500_MSP_MASTER_CLOCK` is the accepted sysclk ID.
- `struct ux500_msp_i2s_drvdata` stores the low-level MSP pointer, regulator, DAI format, TX/RX TDM masks, slots, slot width, master clock, clocks, and QoS state.
- `ux500_msp_dai_set_data_delay()` is declared for data-delay control, though the listed implementation file does not define it.

## Control Flow

The header has no control flow. `ux500_msp_dai.c` fills `struct ux500_msp_i2s_drvdata` during probe and updates it through DAI callbacks. The low-level MSP config builder reads this state to compute protocol and frame settings.

## Dependencies

It includes Linux types/spinlock and `ux500_msp_i2s.h` for low-level MSP structures. It also uses ALSA PCM rate/format macros through included sound headers in consuming files.

## Integration Points

Machine drivers configure `fmt`, `tx_mask`, `rx_mask`, `slots`, `slot_width`, and `master_clk` indirectly through ASoC DAI ops. `ux500_msp_i2s.c` consumes the generated config rather than this header directly in all paths, but the data structure is the shared state between the two layers.

## Risks

Frame-period constants are hand-coded and must match hardware timing expectations. `UX500_I2S_FORMATS` only advertises S16_LE even though the machine code accepts S32_LE before converting slot width, so supported formats depend on complete DAI-link negotiation. The undeclared implementation for `ux500_msp_dai_set_data_delay()` suggests either dead API or implementation outside the listed subset.

## Test/Build Signals

Compile-time validation checks that `ux500_msp_dai.c` and `ux500_msp_i2s.c` agree on `struct ux500_msp_i2s_drvdata` and MSP constants. Runtime signals include correct frame-period selection for 8/16/44.1/48 kHz single-slot streams and 2/8/16-slot TDM streams.
