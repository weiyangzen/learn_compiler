# Research: sources/linux/fs/lockd/nlm.h

## Purpose
`nlm.h` declares core Network Lock Manager protocol constants used by lockd client/server and XDR code. It defines lock status values, procedure numbers, program number, and protocol offset maxima.

## Important APIs/Data Structures
Important constants are `NLM_OFFSET_MAX`, `NLM4_OFFSET_MAX`, `NLM_PROGRAM`, `NLMPROC_*` procedure numbers, and the status enum values from `NLM_LCK_GRANTED` through optional NLMv4 statuses such as `NLM_DEADLCK`, `NLM_ROFS`, `NLM_STALE_FH`, `NLM_FBIG`, and `NLM_FAILED`.

## Control Flow
There is no runtime control flow. The constants drive switch statements, XDR procedure tables, status mapping, and range conversion in other lockd files.

## Dependencies
The only notable conditional dependency is `CONFIG_LOCKD_V4`, which adds the NLMv4-specific status values.

## Integration Points
`clntxdr.c` and `clnt4xdr.c` use the procedure numbers and offset maxima. `clntproc.c` maps status values to errno. Server-side code outside this subset uses the same constants to dispatch requests and encode replies.

## Risks
Changing numeric values would break wire compatibility. Procedure table arrays are indexed by `NLMPROC_*`, so gaps and values must match the NLM protocol. Conditional v4 statuses must remain aligned with v4 XDR and status conversion code.

## Test/Build Signals
Signals are mostly compile-time and interoperability-based: NLM procedure dispatch must match peers, NLMv4 builds must include v4 statuses, and client/server status mapping tests should observe expected errnos.
