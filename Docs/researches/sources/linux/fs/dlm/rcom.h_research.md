# Research: sources/linux/fs/dlm/rcom.h

## Purpose
This header declares the DLM recovery communication API.

## Important APIs/Data Structures
It exposes status, names, lookup, lock-copy, receive-dispatch, and lockspace-not-ready helpers for `struct dlm_ls`, `struct dlm_rsb`, `struct dlm_lkb`, and `struct dlm_rcom`.

## Control Flow
Callers send recovery requests during recovery stages and route incoming `DLM_RCOM` packets to `dlm_receive_rcom()`, which performs the stage-specific dispatch implemented in `rcom.c`.

## Dependencies
The declarations rely on DLM internal recovery and lock structures plus fixed-width integer types.

## Integration Points
Included by `recover.c`, `recoverd.c`, `member.c`, `midcomms.c`, and receive paths that need to send or consume recovery RPCs.

## Risks
The API is sequence-sensitive: callers must pass the active recovery sequence and must not use rcom operations outside the appropriate recovery phase.

## Test/Build Signals
Prototype mismatches fail compilation. Runtime signals include recovery status synchronization, directory name transfer, master lookup replies, and recovered lock-copy completion.
