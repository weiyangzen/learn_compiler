# Research: sources/linux/drivers/s390/cio/fcx.c

## Purpose
`fcx.c` provides helper APIs for constructing and inspecting s390 format-1/FCX transport-command words, transport-command-control blocks, transport-status blocks, DCWs, and TIDAW lists.

## Important APIs and Data Structures
- Exports TCW accessors: `tcw_get_intrg()`, `tcw_get_data()`, `tcw_get_tccb()`, `tcw_get_tsb()`.
- Exports builders: `tcw_init()`, `tcw_finalize()`, `tcw_set_intrg()`, `tcw_set_data()`, `tcw_set_tccb()`, `tcw_set_tsb()`, `tccb_init()`, `tsb_init()`, `tccb_add_dcw()`, and `tcw_add_tidaw()`.
- Uses `struct tcw`, `struct tccb`, `struct tccb_tcat`, `struct dcw`, `struct tidaw`, and `struct tsb` from FCX architecture headers.

## Control Flow
- Callers initialize a TCW with read/write mode, set data/TCCB/TSB/interrogate pointers, add DCWs and optional TIDAWs, then call `tcw_finalize()`.
- `tcw_finalize()` terminates the TIDAW list, appends a TCAT, calculates data counts from DCWs and optional CBC insertion, and fills `tccbl`.
- `tccb_add_dcw()` validates remaining TCCB size, appends aligned DCW/control-data content, and advances `tcal`.

## Dependencies
- Depends on DMA address conversion helpers, FCX constants/macros, alignment helpers, and exported kernel symbol infrastructure.
- Used by `itcw.c` for higher-level incremental TCW construction and by transport-mode CCW users.

## Integration Points
- `device_ops.c` starts TCWs through `ccw_device_tm_start*()`.
- `itcw.c` builds on these low-level helpers to provide safer buffer layout and TTIC handling.

## Risks
- Callers are responsible for supplying suitably addressable and aligned memory; helpers mostly encode addresses rather than allocate memory.
- `tcw_finalize()` assumes contiguous TIDAW storage and a current TCCB `tcal`; stale values produce incorrect counts.
- `calc_cbc_size()` notes an architectural assumption about padding, making CBC accounting a review point.

## Test/Build Signals
- Build should validate all exported symbols against `<asm/fcx.h>` definitions.
- Unit-style tests should construct read and write TCWs, with and without TIDAWs, verify DCW append bounds, final input/output counts, TCAT placement, TIDAW LAST bit, and `ERR_PTR(-ENOSPC)` from oversized TCCBs.
