# Research: sources/linux/tools/perf/util/branch.h

## Purpose
Defines perf branch stack data layouts and branch classification APIs.

## Important APIs/data structures
- `struct branch_flags` maps the packed branch metadata bitfield.
- `struct branch_info`, `branch_entry`, and `branch_stack` model resolved and raw branch samples.
- `perf_sample__branch_entries()` locates the first branch entry depending on whether hardware index is present.
- `struct branch_type_stat` stores aggregate counters.

## Control flow
The inline entry helper checks `sample->branch_stack`, skips the `nr` field, then conditionally skips `hw_idx` when `sample->no_hw_idx` is false.

## Dependencies
Includes perf sample/map-symbol headers, Linux perf event constants, and stdio/types.

## Integration points
Consumed by branch display and sample processing code to interpret `PERF_SAMPLE_BRANCH_STACK` data.

## Risks
The packed bitfield must match kernel perf ABI exactly. Misinterpreting `no_hw_idx` shifts entry parsing and corrupts branch decoding.

## Test/build signals
Parsing tests should cover samples with and without `PERF_SAMPLE_BRANCH_HW_INDEX`.
