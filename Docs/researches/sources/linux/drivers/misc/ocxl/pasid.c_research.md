# Research: sources/linux/drivers/misc/ocxl/pasid.c

## Purpose
Provides simple range allocation and freeing for AFU PASID and ACTAG resources within an OCXL function.

## Important APIs/Data Structures
Uses internal `struct id_range` nodes linked in sorted lists. Public internal APIs are `ocxl_pasid_afu_alloc()`, `ocxl_pasid_afu_free()`, `ocxl_actag_afu_alloc()`, and `ocxl_actag_afu_free()`. Lists are stored in `struct ocxl_fn` as `pasid_list` and `actag_list`.

## Control Flow
`range_alloc()` scans existing ranges, finds the first gap large enough for the requested size, creates a range, and inserts it after the previous range. PASID allocation derives the maximum from `fn->config.max_pasid_log`; ACTAG allocation uses `fn->actag_enabled`. `range_free()` removes the exact matching start/size range and warns if it is absent.

## Dependencies
Depends on OCXL function configuration, Linux lists, allocation helpers, and debug logging. It assumes callers provide any required external serialization.

## Integration Points
OCXL AFU discovery and registration code uses these helpers when dividing function-level PASID/ACTAG capacity across AFUs. Link/context code later consumes PASIDs allocated through this path.

## Risks
The allocator is first-fit and exact-match free only; mismatched frees leak capacity and trigger `WARN_ON`. Boundary logic uses `max_id` as an inclusive maximum but `1 << max_pasid_log` is passed as the limit, so callers must understand the expected PASID count versus maximum-ID convention.

## Test/Build Signals
Useful tests allocate adjacent, fragmented, oversized, and freed ranges for both PASIDs and ACTAGs. Debug builds can inspect the optional range dump output.
