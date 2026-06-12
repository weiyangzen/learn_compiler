# Research: sources/linux/include/linux/netfilter/ipset/ip_set_bitmap.h

## Purpose
`ip_set_bitmap.h` provides kernel-side constants shared by bitmap ipset implementations. It supplements the bitmap UAPI header with maximum range and internal add-result codes.

## Important APIs/Data Structures
- `IPSET_BITMAP_MAX_RANGE` caps bitmap ranges at `0x0000FFFF`.
- The anonymous enum defines internal add outcomes: `IPSET_ADD_STORE_PLAIN_TIMEOUT`, `IPSET_ADD_FAILED`, and `IPSET_ADD_START_STORED_TIMEOUT`.
- The file includes `uapi/linux/netfilter/ipset/ip_set_bitmap.h` for user-visible bitmap attributes and revision constants.

## Control Flow
There are no functions in this header. Bitmap set implementations use the constants while validating create parameters and interpreting add paths that may need to preserve, start, or reject timeout state.

## Dependencies
The only explicit dependency is the bitmap ipset UAPI header. Its consumers also depend indirectly on the generic ipset core defined by `ip_set.h`.

## Integration Points
Bitmap ipset modules include this header when implementing fixed-range membership storage. The result codes integrate add-operation logic with timeout handling in bitmap element storage.

## Risks
The maximum range is a hard constraint; mismatches with bitmap allocation or UAPI validation can produce oversized allocations or rejected valid input. The negative and positive add-result values must remain distinct from ordinary success/error conventions in the caller.

## Test/Build Signals
Build bitmap ipset types and run create/add/delete/test cases at range boundaries, especially `0`, `IPSET_BITMAP_MAX_RANGE`, and over-limit ranges. Timeout-enabled bitmap add tests should exercise each enum outcome.
