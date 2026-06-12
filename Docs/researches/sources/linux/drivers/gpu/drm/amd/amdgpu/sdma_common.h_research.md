# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_common.h

## Purpose
`sdma_common.h` defines shared SDMA UTCL2 cache policy enums for read and write operations.

## Important APIs/Data Structures
The header exports `enum sdma_utcl2_cache_read_policy` with LRU, STREAM, NOA, and DEFAULT values, and `enum sdma_utcl2_cache_write_policy` with LRU, STREAM, NOA, BYPASS, and DEFAULT values. Defaults are NOA for reads and BYPASS for writes.

## Control Flow
The file has no runtime control flow. It supplies constants for packet builders or register programming code.

## Dependencies
There are no direct include dependencies beyond the include guard.

## Integration Points
SDMA packet emission and memory-operation setup code can use these enums to encode L2 cache behavior consistently across SDMA versions.

## Risks
The numeric values are hardware ABI encodings. Changing them would alter packet/register semantics. Defaults encode a policy decision and may not be optimal for every engine generation.

## Test/Build Signals
Build signals come from users compiling against the enum names. Runtime signals would be performance or coherency changes in SDMA copy/fill/page-table operations that use these policies.
