# Research: sources/linux/fs/xfs/libxfs/xfs_errortag.h

## Purpose

`xfs_errortag.h` defines the central set of XFS error-injection tag numbers and the macro table used to generate error-injection knob metadata. These tags are consumed by error-injection checks such as `XFS_TEST_ERROR` to exercise rarely hit failure paths in XFS code.

## Important APIs And Data Structures

- `XFS_ERRTAG_*` constants assign consecutive numeric identifiers to each injectable failure point.
- `XFS_ERRTAG_MAX` defines the array bound for tag storage.
- `XFS_RANDOM_DEFAULT` provides the default randomization divisor for many tags.
- When `XFS_ERRTAG` is defined by the including file, `XFS_ERRTAGS` expands to one invocation per tag with the symbolic suffix, sysfs knob name, and default value.

There are no C structs in this file. Its primary data structure is the macro-generated table of tags.

## Control Flow

The header has two include modes. A normal include exposes the numeric `XFS_ERRTAG_*` constants. An include with `XFS_ERRTAG` defined regenerates the `XFS_ERRTAGS` macro so another file can build tables or switch-like metadata from the same authoritative list.

The include guard deliberately allows reinclusion when `XFS_ERRTAG` is defined, enabling macro-table generation without duplicating the numeric definitions elsewhere.

## Dependencies

The header has no source includes of its own. It depends on consumers preserving the convention that tag numbers remain consecutive because arrays are sized by `XFS_ERRTAG_MAX`. It also depends on external error-injection infrastructure to define `XFS_ERRTAG` and interpret the generated table.

## Integration Points

Call sites such as exchange-mapping completion can test a specific tag, for example `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`, to force an error path. The sysfs/debug infrastructure uses the macro table to expose knobs with names like `dareadbuf`, `bmap_finish_one`, or `exchmaps_finish_one`.

## Risks

The main risk is table drift: adding a numeric tag without adding it to `XFS_ERRTAGS`, or creating non-consecutive numbers, can break knob generation or array indexing. `XFS_ERRTAG_DROP_WRITES` is retained even though support was removed, so code must reject it as invalid while preserving numbering. Defaults vary from always-trigger to randomized delays, so misuse can make tests flaky or too aggressive.

## Test And Build Signals

Build signals include successful compilation in both normal include mode and macro-expansion include mode. Test signals should verify that every numeric tag below `XFS_ERRTAG_MAX` has the expected knob metadata, removed tags are rejected where appropriate, and individual `XFS_TEST_ERROR` call sites can be triggered deterministically in error-injection tests.
