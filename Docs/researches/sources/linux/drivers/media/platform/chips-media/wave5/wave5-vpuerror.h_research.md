# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpuerror.h

## Purpose
This header defines Wave5 firmware error, warning, and debug reason constants. It gives the driver symbolic names for system failure bits, command queue failures, decoder syntax/spec warnings, and the small encoder warning set.

## Important APIs/Data Structures
There are no functions or structs. Important constants include `WAVE5_SYSERR_QUEUEING_FAIL`, `WAVE5_SYSERR_VPU_STILL_RUNNING`, `WAVE5_SYSERR_FATAL_VPU_HANGUP`, command queue errors such as `WAVE5_CMDQ_ERR_CMD_BUF_FULL`, HEVC/AVC SPS/PPS/slice/spec/error codes, decoder warning codes, `WAVE5_ETCWARN_FORCED_SPLIT_BY_CU8X8`, and VCORE debug reason codes.

## Control Flow
The header has no executable control flow. Its constants influence error handling in files such as `wave5-vpu-enc.c` and `wave5-vpuapi.c`, where queueing failure and still-running statuses decide whether to retry, return `-EINVAL`, or time out.

## Dependencies
This header is included by `wave5-vpuapi.h`, making its constants available to the shared API and front ends. It has no external includes of its own.

## Integration Points
`wave5_vpu_enc_start_one_frame()` callers inspect `WAVE5_SYSERR_QUEUEING_FAIL`. Encode/decode close paths compare failure reasons against `WAVE5_SYSERR_VPU_STILL_RUNNING`. Decoder output info structures carry error and warning fields that are interpreted using these constants.

## Risks
The numeric values must match firmware ABI exactly. Most constants are raw values rather than typed enums, so accidental mixing of fail-reason, err-info, warning, and debug fields is possible. The encoder error section is effectively empty except for one warning, so consumers should not assume all firmware encoder failures have a named constant here.

## Test/Build Signals
Build success validates availability of symbols. Runtime signals are useful diagnostics: logged fail reasons should match named constants, close retry behavior should trigger only for `WAVE5_SYSERR_VPU_STILL_RUNNING`, and queueing failures should be reported consistently.
