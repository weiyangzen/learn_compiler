# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.h

## Purpose
Defines telemetry counter names, offset macros, aggregation structs, counter descriptor format, and debugfs attach/detach declarations.

## Important APIs/Data Structures
Important types are `enum adf_tl_counter_type`, `struct adf_tl_dbg_counter`, and `struct adf_tl_dbg_aggr_values`; macros build per-generation offsets and descriptor literals.

## Control Flow
Header-only counter-description contract used by generation-specific telemetry description files and the generic debugfs formatter.

## Dependencies
Uses `offsetof`-based macros against generation-specific layout structs, so it depends on those layout types being available to includers.

## Integration Points
Central glue between `adf_gen6_tl.c` and `adf_tl_debugfs.c`.

## Risks
Offset macros are powerful but brittle; if layout structs drift, every generated counter descriptor becomes wrong.

## Test/Build Signals
Compilation of generation-specific descriptor tables and correct debugfs counter output are the practical signals.
