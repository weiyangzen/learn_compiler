# Research: sources/linux/drivers/media/platform/ti/vpe/sc_coeff.h

## Purpose
`sc_coeff.h` supplies the fixed horizontal and vertical polyphase coefficient tables used by the TI VPE/VIP scaler helper. It maps scale-ratio buckets to luma/chroma coefficient sets.

## Important APIs/Data Structures
Horizontal enum values identify upscaling, ratio buckets below 9/16 through 15/16, and less-or-equal 16/16 scaling. `scaler_hs_coeffs` stores 13 horizontal coefficient sets, each sized for 32 phases, two component sets, and seven active taps. The vertical table later in the file follows the same pattern with five active taps and includes vertical ratio buckets such as upscaling and 1:1 scaling. The tables rely on `SC_NUM_PHASES`, `SC_H_NUM_TAPS`, and `SC_V_NUM_TAPS` from `sc.h`.

## Control Flow
There is no executable control flow. `sc.c` selects an index based on source/destination dimensions, obtains a pointer to one coefficient set, and copies it into aligned coefficient memory while inserting unused tap slots expected by hardware SRAM layout.

## Dependencies
The header depends on scaler geometry constants from `sc.h` and kernel type `u16`. It is included directly by `sc.c`; callers do not need to consume these tables directly.

## Integration Points
`sc_set_hs_coeffs()` indexes `scaler_hs_coeffs` after optional horizontal decimation. `sc_set_vs_coeffs()` indexes the vertical coefficients for upscaling, 1:1, or downscaling ratio buckets. The coefficient contents become DMA/SRAM payload data used by the VPE/VIP scaler hardware.

## Risks
The enum order and array indexes must stay in sync with selection math in `sc.c`. Table dimensions are compile-time contracts; mismatches with phase/tap constants can break builds or copy the wrong amount of data. Coefficients are hardware tuning values, so changes require image-quality validation, not just compilation.

## Test/Build Signals
Build validation is successful compilation of `sc.c` with all table initializers matching declared dimensions. Runtime validation includes scaler output quality across upscaling, 1:1, and each downscale bucket, plus confirmation that coefficient reload flags cause hardware to receive the expected payload.
