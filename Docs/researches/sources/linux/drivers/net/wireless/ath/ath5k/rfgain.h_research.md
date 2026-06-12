# Research: sources/linux/drivers/net/wireless/ath/ath5k/rfgain.h

## Purpose
This header supplies initial RF gain register tables and gain-optimization ladder data for ath5k radios. It supports both one-time RF gain initialization and dynamic gain adjustment for RF5111/RF5112-era hardware.

## Important APIs/Data Structures
- `struct ath5k_ini_rfgain` maps an RF gain register to separate 5 GHz and 2 GHz values.
- Static `rfgain_*` arrays provide 64-entry gain tables for RF5111, RF5112, RF2413, RF2316, RF5413, and RF2425.
- Gain optimization constants define correction limits and thresholds: `AR5K_GAIN_CRN_FIX_BITS_5111`, `AR5K_GAIN_CRN_FIX_BITS_5112`, `AR5K_GAIN_DYN_ADJUST_HI_MARGIN`, `AR5K_GAIN_DYN_ADJUST_LO_MARGIN`, `AR5K_GAIN_CCK_PROBE_CORR`, `AR5K_GAIN_CCK_OFDM_GAIN_DELTA`, and `AR5K_GAIN_STEP_COUNT`.
- `AR5K_GAIN_CHECK_ADJUST()` tests whether a current gain measurement is outside the allowed window.
- `struct ath5k_gain_opt_step` stores a parameter tuple plus gain delta.
- `struct ath5k_gain_opt` stores the default step, count, and optimization ladder.
- `rfgain_opt_5111` and `rfgain_opt_5112` define the actual dynamic gain ladders.

## Control Flow
The header itself is data-only. Runtime RF/gain code selects the correct initial gain table by radio and band, writes the 64 RF gain registers, then uses the optimization ladders to adjust RF-buffer fields when gain measurements leave their configured windows.

## Dependencies
The file depends on RF gain register macros such as `AR5K_RF_GAIN()` and on external runtime structs that carry current gain measurements and window bounds. The optimization parameters correspond to RF-buffer fields defined in `rfbuffer.h`, especially PWD, mixgain, and RF gain select fields.

## Integration Points
- Included by ath5k RF/gain implementation paths that initialize gain tables during reset/channel setup.
- Works with `rfbuffer.h` to mutate analog RF fields during dynamic gain calibration.
- Reset code invokes gain calibration before rewriting RF buffers when older AR5212/RF511x hardware has pending optimization state.
- PHY/radio calibration uses these tables to maintain receive sensitivity and avoid saturation.

## Risks
- The 64-entry tables are hardware-calibrated constants; wrong values can reduce range, break receive sensitivity, or distort transmit behavior.
- The 5 GHz/2 GHz column convention must match caller indexing.
- Optimization ladders use signed small integers with fixed tuple widths; changing tuple order or count without matching caller logic will corrupt RF field programming.
- Only RF5111 and RF5112 have explicit dynamic optimization ladders here; applying that machinery to other radios would need separate validated tables.

## Test/Build Signals
- Build failures catch missing register macros and array type mismatches.
- Runtime validation needs hardware RF tests: scan sensitivity, association stability, throughput, receive RSSI behavior, and dynamic gain adjustment under strong and weak signal conditions.
- Multi-band testing is important because most tables carry separate 5 GHz and 2 GHz columns.
