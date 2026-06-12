# Research: sources/linux/fs/dlm/midcomms.h

## Purpose
This header declares the middle communication interface between raw socket transport and DLM lock/recovery message users.

## Important APIs/Data Structures
It forward-declares `struct midcomms_node` and declares buffer validation/processing, message handle allocation/commit, address lookup, version waiting, lifecycle operations, member add/remove, unacked-message resend, node debug accessors, raw message send, and cache creation.

## Control Flow
The API implies this sequence: initialize/start, ensure node address records exist, wait for version negotiation when needed, allocate and commit message handles for outgoing packets, process incoming buffers from lowcomms, then shutdown/close/stop/exit.

## Dependencies
It depends on DLM internal packet and socket address types being visible to includers. Implementation depends on lowcomms and memory cache setup.

## Integration Points
Lowcomms includes this header for incoming-buffer callbacks. Recovery and lock send paths include it to allocate outgoing message handles. Debugfs uses node accessors for communication state.

## Risks
Callers that successfully obtain a `dlm_mhandle` must commit it to release internal SRCU coverage and ownership. Raw message send bypasses normal construction and is therefore primarily a debug surface.

## Test/Build Signals
Build signals include prototype consistency with `midcomms.c`. Runtime signals include successful packet validation, successful handle commit, and correct node state visibility through debug helpers.
