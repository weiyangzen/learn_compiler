# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_guc_buf_kunit.c

## Purpose
This KUnit file tests GuC buffer allocation/management behavior over a controlled fake GGTT region.

## Important APIs/Data Structures
It defines `DUT_GGTT_START`, `DUT_GGTT_SIZE`, a static-stub replacement for managed BO creation, `guc_buf_test_init()`, and cases for smallest/largest allocation, granularity, uniqueness, overlap, reuse, oversize failure, flush, lookup, data, and class handling.

## Control Flow
Initialization stubs BO allocation and creates a fake GuC buffer manager. Individual tests allocate buffers of specific sizes/classes, compare GGTT offsets, verify lookup and reuse behavior, flush state, and ensure invalid/too-large requests fail.

## Dependencies
It depends on KUnit static stubs, Xe GuC buffer manager APIs, fake BO allocation behavior, and Xe device test initialization.

## Integration Points
The suite exercises GuC buffer manager contracts used by GuC communication or firmware data allocation paths without needing live hardware.

## Risks
The fake managed BO replacement must mirror enough of real allocation semantics to catch manager regressions. Alignment/granularity mistakes could pass for one size but fail with actual GGTT constraints.

## Test/Build Signals
Suite name is `guc_buf`. Passing signals include non-overlap, deterministic reuse, class/data tracking, flush behavior, and rejection of buffers larger than the fake GGTT range.
