# Research: sources/linux/lib/zlib_dfltcc/dfltcc.c

## Purpose
`dfltcc.c` provides shared DFLTCC support for both deflate and inflate: formatting operation-ending messages and resetting/querying the hardware state block.

## Important APIs/Data Structures
- `oesc_msg()` converts a nonzero Operation-Ending-Supplemental Code into `strm->msg` text when not in static/pre-boot builds.
- `dfltcc_reset_state()` queries available DFLTCC functions via `DFLTCC_QAF`, stores the resulting function/format bitmap, and resets `struct dfltcc_param_v0`.
- The function works on `struct dfltcc_state`, which embeds the parameter block, available-function query result, and message buffer.

## Control Flow
Reset first checks `is_dfltcc_enabled()`. If the facility is available, it calls the generic `dfltcc()` wrapper with `DFLTCC_QAF` and copies the query result into `af`; otherwise it clears `af`. It then zeroes the operational parameter block and sets new-task and reserved IBM fields for the next compress/expand operation.

## Dependencies
The file includes `dfltcc_util.h` for the inline instruction wrapper and bit/function constants, `dfltcc.h` for state structures, and Linux export/module headers.

## Integration Points
`dfltcc_reset_deflate_state()` and `dfltcc_reset_inflate_state()` call this reset helper. `dfltcc_deflate.c` and `dfltcc_inflate.c` use `oesc_msg()` to surface hardware operation supplemental codes through the zlib stream message field.

## Risks
Incorrectly copying the QAF result would make feature detection unreliable. The reset sequence must preserve the query result while clearing the operational parameter block; swapping the order would erase availability data. In static builds, OESC messages are intentionally suppressed.

## Test/Build Signals
Build requires s390 DFLTCC headers and `CONFIG_ZLIB_DFLTCC`. Runtime tests should exercise both enabled and disabled facility paths and verify fallback behavior when the available-function bitmap is zero.
