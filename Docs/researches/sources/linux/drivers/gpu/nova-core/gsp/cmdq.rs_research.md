# Research: sources/linux/drivers/gpu/nova-core/gsp/cmdq.rs

## Purpose
This file implements the shared-memory command and message queue transport used for RPC-style communication between the CPU driver and GSP firmware.

## Important APIs and Data Structures
`CommandToGsp` describes outbound commands, optional variable payloads, and reply type. `MessageFromGsp` describes inbound message parsing. `NoReply` marks fire-and-forget commands. `MsgqData`, `Msgq`, and `GspMem` define the shared queue memory layout. `DmaGspMem` owns the coherent shared memory and pointer manipulation. `Cmdq` is the public mutex-protected queue object.

## Control Flow
`Cmdq::new()` allocates `GspMem`, initializes self-PTEs and CPU queue headers, and stores the DMA handle. Sending locks the queue, optionally splits large payloads, allocates write space in the circular CPU queue, initializes the GSP message header and command, writes variable payload bytes, computes checksum, advances the CPU write pointer, and notifies GSP through `NV_PGSP_QUEUE_HEAD`. Receiving polls for GSP queue data, validates length and checksum, parses the expected message, advances CPU read pointer, and returns `ERANGE` for recognized but nonmatching messages.

## Dependencies
The module depends on coherent DMA, generated GSP protocol wrappers from `gsp/fw.rs`, pointer projection, `SBufferIter`, kernel mutexes, polling/timeouts, byte transmutation, generated registers, and continuation splitting.

## Integration Points
`Gsp::new()` constructs `Cmdq`; `gsp/boot.rs` sends early system/registry commands and later waits for init messages; `gsp/commands.rs` implements concrete commands over these traits. GSP firmware receives the queue DMA address via RM arguments.

## Risks
Circular-buffer ownership relies on correct read/write pointer interpretation and memory ordering in `gsp_mem`. Unsafe slice construction must preserve non-overlap and bounds invariants. Incorrect checksum or message length handling can desynchronize the queue. Holding the mutex across send+receive serializes commands but also means a stuck reply blocks other RPC traffic.

## Test/Build Signals
Signals include successful command queue allocation, command send debug logs, checksum validation, timeout behavior when GSP is unresponsive, handling of unrelated messages via `ERANGE`, and successful GSP init-done/static-info exchanges.
