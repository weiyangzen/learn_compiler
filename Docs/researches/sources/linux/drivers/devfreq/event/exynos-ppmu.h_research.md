# Research: sources/linux/drivers/devfreq/event/exynos-ppmu.h

## Purpose
`exynos-ppmu.h` defines the register map, counter IDs, event encodings, and mode bits for Exynos PPMU v1.1 and v2.0 hardware. It is the compile-time hardware contract used by `exynos-ppmu.c`.

## Important APIs/data structures
- Enums describing:
  - enable state: `enum ppmu_state`
  - counter selectors: `enum ppmu_counter`
  - v1 event types: `enum ppmu_event_type`
  - v1 register offsets: `enum ppmu_reg`
  - v2 modes: `enum ppmu_v2_mode`
  - v2 event types: `enum ppmu_v2_event_type`
  - v2 register offsets: `enum ppmu_V2_reg`
- Helper macros:
  - counter masks such as `PPMU_CCNT_MASK`, `PPMU_PMCNTx_MASK`
  - PMNC bit masks and shifts
  - indexed register helpers `PPMU_PMNCT(x)`, `PPMU_BEVTxSEL(x)`, `PPMU_V2_PMNCT(x)`, `PPMU_V2_CH_EVx_TYPE(x)`

## Control flow
- No executable control flow is implemented here.
- The header enables the driver’s control flow by providing the offsets and masks needed to enable counters, reset PMNC, program event selectors, and read 32-bit or split high/low counters.

## Dependencies
- Kernel bit macro support such as `BIT()`.
- Direct coupling to Samsung PPMU register layouts.

## Integration points
- Included by `exynos-ppmu.c`.
- Supports both legacy and v2 backend operation without separate per-version headers.

## Risks
- The file intentionally carries overlapping macro names for PMNC-related bits across versions; that keeps the C source compact but increases the chance of accidental misuse.
- Hardware revisions not matching these enums/macros would require source changes, not only DT changes.

## Test/build signals
- The immediate signal is successful compilation of the PPMU driver.
- Runtime correctness is reflected in valid cycle and load counters being read from the offsets defined here for both matched compatible strings.
