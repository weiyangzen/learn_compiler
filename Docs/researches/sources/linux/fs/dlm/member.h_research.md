# Research: sources/linux/fs/dlm/member.h

## Purpose
This header declares the membership and slot-management API used by DLM recovery and lockspace control code.

## Important APIs/Data Structures
It exposes lockspace start/stop (`dlm_ls_stop()`, `dlm_ls_start()`), member cleanup, membership queries, recovery membership calculation, slot versioning/copy/assignment helpers, and `dlm_lsop_recover_done()`.

## Control Flow
The expected flow is stop lockspace, start a new recovery argument set, recover members, wait/copy/assign slots, and notify lockspace operations when recovery completes.

## Dependencies
The declarations use `struct dlm_ls`, `struct dlm_recover`, `struct dlm_header`, `struct dlm_rcom`, `struct dlm_member`, and `struct dlm_slot` from DLM internal headers.

## Integration Points
`recoverd.c`, `recover.c`, `rcom.c`, and lockspace lifecycle code include this header to coordinate membership changes and recovery barriers.

## Risks
The API passes mutable lockspace and recovery structures across multiple recovery stages, so callers must hold the correct recovery locks and honor stop/start sequencing.

## Test/Build Signals
Build signals include prototypes matching `member.c`. Runtime signals include successful lockspace stop/start transitions, stable slot exchange in recovery status RPCs, and correct member removal detection.
