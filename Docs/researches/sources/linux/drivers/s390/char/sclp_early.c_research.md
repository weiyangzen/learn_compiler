# Research: sources/linux/drivers/s390/char/sclp_early.c

## Purpose
Detects early SCLP machine facilities, console capabilities, IPL information, and core information during boot before the full SCLP driver is initialized.

## Important APIs/Data Structures
Defines global `struct sclp_info sclp` and cached `sclp_ipl_info`. Functions include `sclp_early_detect()`, `sclp_early_get_ipl_info()`, and `sclp_early_get_core_info()`. It reads `struct read_info_sccb` from `sclp_early_get_info()`.

## Control Flow
`sclp_early_detect()` first populates the global `sclp` facility fields from the early read-info SCCB. It then writes zero event masks through the early mask path and derives line-mode/VT220 console support from returned remote masks. Core info reads allocate low memory, issue early Read CPU Info, validate response `0x0010`, and fill the caller's core info.

## Dependencies
Depends on early SCLP command helpers, memblock, facility tests, IPL/loadparm definitions, CPU address detection, and `sclp_sdias.h` for dump-related integration.

## Integration Points
Boot code calls these functions before normal drivers. Many runtime SCLP files depend on the populated global `sclp` capability fields.

## Risks
Facility decoding is offset-sensitive; fields are checked against `cpuoff` when newer bytes may be absent. If early read-info failed, most detection silently becomes unavailable.

## Test/Build Signals
Runtime signals include populated `sclp.facilities`, memory region size fields, console capability flags, IPL info, and successful early CPU info response.
