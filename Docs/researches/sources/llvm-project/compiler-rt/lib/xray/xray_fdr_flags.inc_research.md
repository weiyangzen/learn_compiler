# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_flags.inc

## Purpose

`xray_fdr_flags.inc` is the single macro list defining FDR-mode runtime options, their types, defaults, and help text.

## Important APIs and Data Structures

The file requires `XRAY_FLAG` to be defined by includers. It defines `func_duration_threshold_us`, `grace_period_ms`, `buffer_size`, `buffer_max`, and `no_file_flush`.

## Control Flow

The file contributes to control flow indirectly. Defaults are materialized by `FDRFlags::setDefaults()`, parser registrations by `registerXRayFDRFlags()`, and runtime behavior by FDR logging reads of the resulting fields.

## Dependencies

Its only direct dependency is the includer's `XRAY_FLAG` macro. Types such as `int` and `bool` must be valid in every inclusion context.

## Integration Points

`xray_fdr_flags.h` uses this list to define `FDRFlags`; `xray_fdr_flags.cpp` uses it to initialize and register fields; `xray_fdr_logging.cpp` uses the parsed values to size the buffer queue, compute cycle thresholds, delay flushing, and optionally skip file writes.

## Risks

Defaults directly affect memory consumption and trace loss. Large `buffer_size` or `buffer_max` values increase preallocated memory, while small values can drop records. `no_file_flush` changes whether finalized data reaches disk, so tests must distinguish in-memory buffer processing from file flushing.

## Test and Build Signals

Signals include compile failures when `XRAY_FLAG` is absent, parser help output listing each flag, FDR mode honoring default buffer size/count, and option override tests for thresholds, grace period, and `no_file_flush`.
