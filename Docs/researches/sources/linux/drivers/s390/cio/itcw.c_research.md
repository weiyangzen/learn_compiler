# Research: sources/linux/drivers/s390/cio/itcw.c

## Purpose
`itcw.c` builds higher-level incremental TCW objects in caller-provided contiguous storage. It lays out TCW, optional interrogate TCW, TCCB, TSB, and TIDAW lists with required alignment and 4 KB crossing rules.

## Important APIs and Data Structures
- Defines private `struct itcw` containing main/interrogate TCW pointers and TIDAW counters.
- Exports `itcw_get_tcw()`, `itcw_calc_size()`, `itcw_init()`, `itcw_add_dcw()`, `itcw_add_tidaw()`, `itcw_set_data()`, and `itcw_finalize()`.
- Uses lower-level FCX helpers from `fcx.c`.

## Control Flow
- `itcw_calc_size()` estimates buffer size including alignment padding and extra TIDAW slots for page-boundary TTIC entries.
- `itcw_init()` validates the 2 GB address limit, clears the buffer, lays out each chunk with `fit_chunk()`, initializes TCWs/TCCBs/TSBs, and optionally creates a finalized interrogate TCW.
- `itcw_add_dcw()` appends DCWs to the main TCCB.
- `itcw_add_tidaw()` auto-inserts TTIC TIDAWs when the next TIDAW would cross a page boundary and rejects capacity overflow.
- `itcw_finalize()` delegates final count/length calculation to `tcw_finalize()`.

## Dependencies
- Depends on `<asm/fcx.h>`, `<asm/itcw.h>`, DMA address conversion, page alignment rules, `ERR_PTR()`, and the `fcx.c` helper API.

## Integration Points
- Transport-mode CCW users can build a TCW through ITCW and then submit it with `ccw_device_tm_start*()`.
- Interrogate TCWs built here are linked into the main TCW through `tcw_set_intrg()`.

## Risks
- Buffer sizing and layout are caller-visible; underestimating size returns `ERR_PTR(-ENOSPC)` or creates partial initialization state.
- The 2 GB limit and 4 KB crossing rules are architecture constraints; bypassing these helpers in callers can break hardware execution.
- TTIC insertion changes the number of consumed TIDAW slots, so callers must size for maximum entries rather than payload entries alone.

## Test/Build Signals
- Build should catch FCX/ITCW struct compatibility and exported symbols.
- Tests should validate calculated size, alignment, 2 GB rejection, read/write mode setup, optional interrogate construction, DCW bounds, TTIC insertion near page boundaries, and final TCW count fields.
