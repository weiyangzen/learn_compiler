# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_sf.h

## Purpose
This header defines Rogue firmware string-format trace IDs and the kernel-side table used to decode firmware trace messages. It is a trace compatibility contract: IDs encode message number, log group, and parameter count, and the table maps those IDs to printf-style format strings.

## Important APIs/Data Structures
- `enum rogue_fw_log_sfgroups` defines trace groups such as main, cleanup, context switch, PM, RTD, SPM, MTS, BIF, miscellaneous, power, HWR, HWPerf, RPM, DMA, and debug.
- `PVR_SF_STRING_MAX_SIZE` limits firmware string storage.
- `struct rogue_fw_stid_fmt` is an ID plus fixed-size string representation.
- `ROGUE_FW_LOG_CREATESFID()` encodes ID number, group ID, parameter count, and marker bits into a 32-bit trace ID.
- `ROGUE_FW_LOG_VALIDID()`, `ROGUE_FW_SF_GID()`, and `ROGUE_FW_SF_PARAMNUM()` decode or validate trace IDs.
- `struct rogue_km_stid_fmt` and `stid_fmts[]` map trace IDs to kernel format strings.
- `ROGUE_FW_SF_FIRST`, `ROGUE_FW_SF_MAIN_ASSERT_FAILED`, and `ROGUE_FW_SF_LAST` define sentinel/known IDs.

## Control Flow
There is no runtime logic in the header beyond macro expansion and static table initialization. At trace decode time, callers validate an ID, determine its group and parameter count, find the matching `stid_fmts[]` entry, and format the firmware trace payload with the associated string.

## Dependencies
The header does not include external headers directly. It assumes fixed-width integer types such as `u32` are available from the including context.

## Integration Points
This file integrates with the trace buffer structures in `pvr_rogue_fwif.h`. The log group IDs align with `ROGUE_FWIF_LOG_TYPE_GROUP_*` masks, allowing host-side filtering and decode. Firmware and kernel must preserve table order and IDs for historical trace compatibility.

## Risks
- The header explicitly warns not to rearrange or delete log group or string-format entries. Doing so breaks trace compatibility with existing firmware.
- Format strings and encoded parameter counts must match. A mismatch can corrupt trace decoding or print misleading values.
- The table is large and static; duplicate IDs or invalid marker bits would only be caught by dedicated validation or trace failures.

## Test/Build Signals
- Build coverage verifies table syntax and macro expansion.
- Trace decode tests should check that known IDs validate, map to expected groups, and report the expected parameter counts.
- Firmware trace collection during real workloads is the best integration signal because it exercises both ID generation and host decode.
