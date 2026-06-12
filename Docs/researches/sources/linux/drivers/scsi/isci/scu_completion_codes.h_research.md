# Research: sources/linux/drivers/scsi/isci/scu_completion_codes.h

## Purpose
`scu_completion_codes.h` defines the bit masks, shifts, helper macros, and normalized status constants used to decode SCU hardware completion entries. Request completion handling depends on this file to distinguish task completions, unsolicited frames, events, notifications, transport-layer status, SDMA status, protocol engine, port, and completion index fields.

## Important APIs and Data Structures
The file is macro-only. Type extraction macros include `SCU_GET_COMPLETION_TYPE()`, `SCU_GET_COMPLETION_STATUS()`, `SCU_GET_COMPLETION_TL_STATUS()`, `SCU_GET_COMPLETION_SDMA_STATUS()`, `SCU_GET_COMPLETION_PEG()`, `SCU_GET_COMPLETION_PORT()`, `SCU_GET_PROTOCOL_ENGINE_INDEX()`, and `SCU_GET_COMPLETION_INDEX()`. Construction/normalization helpers include `SCU_COMPLETION_TYPE()`, `SCU_MAKE_COMPLETION_STATUS()`, and `SCU_NORMALIZE_COMPLETION_STATUS()`.

Completion type constants include task, SDMA, unsolicited frame, event, and notify completions. Frame helpers include `SCU_GET_FRAME_INDEX()` and `SCU_GET_FRAME_ERROR()`. Normalized task status constants cover good completion, CRC/response checks, link-layer errors, unexpected frames/data, SMP errors, task abort, open rejects, invalid entries, and STP resource/protocol/rate rejects.

## Control Flow
This header has no executable flow, but it defines the decode path used by `request.c`. A completion word is first classified by type, then request code compares `SCU_GET_COMPLETION_TL_STATUS(code)` against `SCU_MAKE_COMPLETION_STATUS(SCU_TASK_DONE_*)`. When completion status needs to be reported upward, `SCU_NORMALIZE_COMPLETION_STATUS()` converts the masked TL bits back into the unshifted controller-specific code.

## Dependencies
The macros assume `u32` is available from included kernel or driver headers. No direct source dependency is declared in the header. Consumers must pass full hardware completion words or pre-masked TL-status fields consistently; mixing the two can produce incorrect comparisons.

## Integration Points
`request.c` uses these constants to update `ireq->scu_status`, choose `ireq->sci_status`, decide whether to wait for more frames, complete or abort requests, trigger retries, request device resets, and initiate RNC suspends. Controller interrupt/completion processing also uses type and index extraction to route completions to task, event, or frame handlers.

## Risks
Several constants intentionally alias the same numeric value for different protocol interpretations, such as CRC/check-response, NAK/CMD link errors, and SMP-specific aliases. Decoding must consider protocol and state, not just the number. The file contains two constants written with `U32` rather than `u32`, which could be a build risk if those macros are ever used in a context where `U32` is not defined. Incorrect masks or shifts would break every request completion path.

## Test and Build Signals
Build validation should include all users of the status constants, especially any use of the `U32`-typed macros. Runtime signals include correct routing of task, event, and frame completions; correct libsas status after good, underrun, response-valid, abort, open-reject, and retry completions; and no spurious wrong-state warnings caused by misdecoded completion type or index.
