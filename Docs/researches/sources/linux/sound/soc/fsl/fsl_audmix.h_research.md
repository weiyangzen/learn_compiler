# Research: sources/linux/sound/soc/fsl/fsl_audmix.h

## Purpose

This header defines AUDMIX supported PCM formats, register offsets, control/status/attenuation bitfields, basic constants, and private state for the AUDMIX ASoC DAI driver.

## Important APIs and Data Structures

- `FSL_AUDMIX_FORMATS` advertises S16_LE, S24_LE, and S32_LE.
- Register offsets cover control/status plus two attenuation-control banks.
- Control macros pack mixer clock, output source, output width, output clock polarity, error masks, sync mode, and sync source fields.
- Status macros expose rate-difference, clock-difference, and mix-status fields.
- Attenuation masks describe enable, up/down, step divider, initial value, step factors, target, current value, and step counter fields.
- `struct fsl_audmix` stores optional child platform device, regmap, IPG clock, a spinlock, and the active-TDM bitmask.

## Control Flow

The header has no execution flow. `fsl_audmix.c` uses the macros in ALSA controls, DAI format programming, regmap defaults/access policies, and runtime state transitions. `struct fsl_audmix` is allocated during probe and used as DAI/component private data.

## Dependencies

The header assumes ALSA PCM format bit definitions, `BIT()`, platform device, regmap, clk, and spinlock types are available from including files. Its register offsets are specific to AUDMIX hardware starting at offset `0x200`.

## Integration Points

- ALSA mixer controls in `fsl_audmix.c` use these bitfields to read/write `FSL_AUDMIX_CTR` and attenuation registers.
- Runtime PM uses `ipg_clk` in `struct fsl_audmix`.
- The active TDM bitmask tracks DAIs by driver id and gates routing changes.
- Regmap readable/writeable/default lists mirror the offsets declared here.

## Risks

- `FSL_AUDMIX_MAX_DAIS` is set to 2 even though the implementation declares two playback DAIs plus one capture DAI; any future user of this macro needs semantic clarification.
- Output-width enum strings in the C file must remain consistent with `FSL_AUDMIX_CTR_OUTWIDTH_MASK` encodings.
- Status registers are readable but not writeable; adding clear-on-write behavior would require regmap policy updates.

## Test and Build Signals

- Header changes should be compiled with `fsl_audmix.c` to catch field-width and mask misuse.
- Register-level tests should verify ALSA controls update only intended bits and preserve unrelated control fields.
