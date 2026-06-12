# Research: sources/linux/sound/soc/codecs/da732x_reg.h

## Purpose

`da732x_reg.h` is the DA732x hardware register and bitfield map used by the codec implementation. It names register addresses from status and bias through inputs, outputs, charge pump, PLL, clocks, AIFs, DSP routing, ADC/DAC/EQ blocks, DMA, brownout, and unlock, then defines the bit masks and encoded values needed by `da732x.c`.

## Important APIs and Data Structures

- Register address macros define the full 8-bit register address space used by regmap, ending at `DA732X_MAX_REG`/`DA732X_REG_UNLOCK`.
- Status and ID masks expose PLL lock/MCLK detect/headphone detect/brownout bits and revision major/minor fields.
- Bias, reference, micbias, mic, AUX, input mux, and zero-crossing macros support the analog input path.
- Headphone/lineout, charge-pump, DAC-offset, output-offset, high-impedance, mute, and output-enable macros support output routing and calibration.
- PLL, clock-enable, sample-rate, AIF, PC, data-route, and DSP-control macros support DAI and digital subsystem setup.
- ADC/DAC power, select, HPF, softmute, EQ, and DMA macros support DAPM widgets and ALSA controls.

## Control Flow

The header itself is declarative. `da732x.c` uses these definitions in every hardware-facing control flow: regmap defaults refer to register addresses, HPF controls update `DA732X_HPF_MASK`, ADC DAPM events toggle reset/power/clock bits, output DAPM events set high-impedance and enable bits, DAI format and hw_params write AIF and sample-rate fields, PLL setup writes divider/control fields, bias transitions program reference/bias/charge-pump/DSP routing, and calibration loops read comparator bits while writing offset registers.

## Dependencies

- Included by `da732x.c` after `da732x.h`.
- Assumes 8-bit register and value widths matching the regmap configuration in the implementation.
- Complements non-register constants such as DAI IDs, clock rates, and calibration indexes from `da732x.h`.

## Integration Points

- `DA732X_MAX_REG` bounds the regmap.
- `DA732X_REG_HPL_DAC_OFF_CNTL` and `DA732X_REG_HPR_DAC_OFF_CNTL` are marked volatile in `da732x.c` because their comparator bits change during calibration.
- AIF register definitions are used by both DAI drivers through their `.base` fields and DAI ID dispatch.
- DAPM route and widget register fields map directly to the user-visible endpoints and controls exposed by the component.

## Risks

- This header contains many raw encoded values; a wrong shift or mask can silently misprogram unrelated hardware bits.
- Some comments and names appear inconsistent, such as `DA732x_REG_DAC1/2/3_HPG` in an HPF comment and duplicated `B7` in an EQ comment.
- `DA723X_CP_DIS` appears with a `DA723X` prefix while used by the DA732x driver; it may be intentional legacy naming or a typo.
- Register defaults in `da732x.c` must stay aligned with these addresses; no compile-time check ensures semantic correctness.
- Several controls use these macros for user-facing mixer ranges, so mistakes surface as incorrect ALSA controls rather than immediate build failures.

## Test and Build Signals

- Compile coverage is through `da732x.c` and its regmap defaults, controls, DAPM widgets, and DAI callbacks.
- Useful validation includes regmap read/write traces for probe and bias transitions, DAI format programming, HPF/EQ control writes, ADC/DAC DAPM power sequencing, charge-pump behavior, and offset calibration comparator reads.
- There are no standalone tests for the register map; hardware smoke tests and static review against the datasheet are the practical validation path.
