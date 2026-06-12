# Research: sources/linux/drivers/staging/sm750fb/ddk750_display.h

## Purpose
`ddk750_display.h` defines the encoded display-output requests used by the SM750 DDK layer. It provides bit masks, usage markers, and precomposed output modes for routing LCD/CRT outputs to primary or secondary display controllers.

## Important APIs/Data Structures
- `PNL_2_*` macros encode panel path selection between primary and secondary controllers.
- `PRI_TP_*` and `SEC_TP_*` encode primary/secondary timing and plane enable/disable requests.
- `PNL_SEQ_*` encodes panel power sequence on/off intent.
- `DUAL_TFT_*` encodes dual digital output control.
- `CRT_2_*` encodes CRT path selection between primary and secondary controllers.
- `DAC_*` encodes DAC power state.
- `DPMS_*` encodes CRT DPMS state.
- `enum disp_output` combines these fields into modes such as `do_LCD1_PRI`, `do_LCD1_SEC`, `do_LCD2_PRI`, `do_LCD2_SEC`, `do_CRT_PRI`, and `do_CRT_SEC`.
- `ddk750_set_logical_disp_out()` applies an encoded output request.

## Control Flow
The header has no runtime control flow. Its macros encode both value bits and higher-half usage masks. The implementation checks usage bits before applying each part of an output request, allowing a single enum value to express several register changes.

## Dependencies
The header uses the kernel `BIT()` macro through existing include context. The implementation in `ddk750_display.c` depends on the exact offset/mask/usage encoding defined here.

## Integration Points
Higher-level mode/output setup passes `enum disp_output` values to `ddk750_set_logical_disp_out()`. The display implementation decodes these fields to program panel path, CRT path, timing/plane enables, panel sequencing, dual-TFT, DAC, and DPMS controls. `ddk750_power.h` supplies DPMS and DAC operations that some encoded values request.

## Risks
- The encoding is compact but non-obvious; incorrect offset or mask changes can silently route outputs incorrectly.
- Usage bits are derived by shifting masks left 16 bits, so any overlap between low control bits and usage bits would break decoding.
- The enum entries include multiple hardware operations, making partial output changes hard to express safely.
- Commented-out DSUB enum variants indicate naming or output mapping history that may confuse future changes.

## Test/Build Signals
- Build coverage should catch missing `BIT()` definitions or prototype drift.
- Unit-style macro checks can validate that each enum sets expected usage bits and value fields.
- Hardware validation should exercise each enum entry and confirm display routing, DAC state, and DPMS behavior.
- Review any new output mode for non-overlapping usage masks and correct primary/secondary path selection.
