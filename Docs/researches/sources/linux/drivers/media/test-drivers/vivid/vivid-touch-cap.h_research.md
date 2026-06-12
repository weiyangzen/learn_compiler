# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-touch-cap.h

## Purpose
`vivid-touch-cap.h` defines touch capture geometry/pattern constants, the test pattern enum, and touch capture API declarations.

## Important APIs/Data Structures
Constants include `VIVID_TCH_HEIGHT`, `VIVID_TCH_WIDTH`, minimum/limit pressure values, sequence count, and pattern count. `enum vivid_tch_test` lists generated gesture patterns. The header declares touch vb2 ops, format/input functions, `vivid_fillbuff_tch()`, `vivid_set_touch()`, and stream-parameter getter.

## Control Flow
Touch setup uses `vivid_set_touch()` to initialize `dev->tch_format`. The queue uses `vivid_touch_cap_qops`; ioctls call the declared format/input helpers; the touch thread calls `vivid_fillbuff_tch()`.

## Dependencies
It assumes V4L2/vb2/file types and vivid structures are available from includers.

## Integration Points
Included by touch capture and touch kthread files.

## Risks
Changing dimensions or sequence constants changes the generated touch ABI and pattern cadence. Enum order is used directly by modulo arithmetic in buffer generation.

## Test/Build Signals
Build detects prototype mismatches. Runtime validation is reported touch format dimensions and expected gesture pattern sequence.
