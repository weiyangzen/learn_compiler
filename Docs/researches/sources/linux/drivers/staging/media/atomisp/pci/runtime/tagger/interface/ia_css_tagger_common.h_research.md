# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/tagger/interface/ia_css_tagger_common.h

## Purpose

`ia_css_tagger_common.h` defines shared tagger data used by AtomISP host and SP/runtime components. The tagger appears to associate frame identifiers with parameter identifiers and lightweight per-entry state in a bounded circular buffer.

## Important APIs and Data Structures

`MAX_CB_ELEMS_FOR_TAGGER` is set to 14 and is documented as one less than `NUM_CONTINUOUS_FRAMES` in `sh_css_internal.h`. This constant bounds the tagger circular buffer.

`ia_css_tagger_buf_sp_elem_t` is the tagger buffer element type. It contains:

- `frame`, a `u32` frame value.
- `param`, a `u32` parameter value associated with the frame.
- `mark`, a `u8` marker state.
- `lock`, a `u8` lock state.
- `exp_id`, a `u8` exposure identifier used only for debugging.

## Control Flow

This header has no executable control flow. It defines constants and a structure that other tagger code can use to implement circular-buffer operations, marking, locking, and debug tracking.

## Dependencies

The header includes `system_local.h` and `type_support.h`, providing platform-local declarations and fixed-width types such as `u32` and `u8`.

## Integration Points

The `ia_css_tagger_buf_sp_elem_t` type is an integration contract for tagger state shared across runtime layers. Because the type name includes `_sp_`, the structure may be consumed by SP-visible code or copied into SP memory. The `MAX_CB_ELEMS_FOR_TAGGER` value must remain consistent with the frame pipeline's `NUM_CONTINUOUS_FRAMES` setting.

## Risks

The header does not include a compile-time assertion tying `MAX_CB_ELEMS_FOR_TAGGER` to `NUM_CONTINUOUS_FRAMES`, so the documented relationship can drift.

If this structure is shared with firmware, its implicit padding and field offsets matter. There is no size or offset assertion here, unlike the SP control communication structure.

The semantics of `mark` and `lock` are not encoded as enums, which makes it easier for callers to disagree on valid values.

## Test and Build Signals

Build coverage should ensure all users see the same fixed-width type definitions and that no conflicting tagger buffer size is introduced elsewhere.

Behavioral tests belong in tagger implementation code and should cover circular-buffer capacity, frame/parameter association, mark and lock transitions, and debug `exp_id` propagation. ABI tests would be useful if the structure is exchanged with SP firmware.
