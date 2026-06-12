# Research: sources/linux/lib/zlib_dfltcc/dfltcc.h

## Purpose
`dfltcc.h` defines the s390 DEFLATE CONVERSION CALL parameter blocks, tuning constants, state extension layout, and global enablement check used by the DFLTCC zlib acceleration layer.

## Important APIs/Data Structures
- `struct dfltcc_qaf_param` models the Query Available Functions result.
- `struct dfltcc_param_v0` models the DFLTCC parameter block for GDHT, CMPR, and XPND, with static assertions for ABI size and `csb` offset.
- `struct dfltcc_state` is the common parameter/query/message extension.
- `struct dfltcc_deflate_state` adds deflate-specific level mask and block-threshold tuning.
- `GET_DFLTCC_STATE()` locates the hardware extension immediately after normal zlib state with 8-byte alignment.
- `is_dfltcc_enabled()` checks the kernel command-line support mode and s390 facility bit 151.

## Control Flow
The header supplies inline enablement and layout macros rather than an algorithm. Runtime DFLTCC paths first use `is_dfltcc_enabled()`, then inspect `dfltcc_state->af` function bits populated by reset.

## Dependencies
It includes `../zlib_deflate/defutil.h` for deflate state sizing and zlib types, `<asm/facility.h>` for `test_facility()`, and `<asm/setup.h>` for the global `zlib_dfltcc_support` policy.

## Integration Points
Both deflate and inflate DFLTCC files include this header. `deflate.c` and `infutil.h` allocate extra space that must match `GET_DFLTCC_STATE()` assumptions. The `DEFLATE_DFLTCC_ENABLED()` macro feeds the public `zlib_deflate_dfltcc_enabled()` helper.

## Risks
The parameter block layout is hardware ABI, so field reordering or packing changes would break the instruction call. Alignment is critical: the code asserts the extension placement in workspace structs. The level-mask defaults choose acceleration only for level 1 except full debug mode, so policy changes affect compression ratio/performance expectations.

## Test/Build Signals
Static assertions catch many ABI layout changes at build time. A DFLTCC-enabled s390 build plus runtime facility probing verifies `is_dfltcc_enabled()` and extension placement.
