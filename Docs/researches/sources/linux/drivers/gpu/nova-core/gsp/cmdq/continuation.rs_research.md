# Research: sources/linux/drivers/gpu/nova-core/gsp/cmdq/continuation.rs

## Purpose
This file implements continuation-record support for GSP commands whose payloads exceed one queue element.

## Important APIs and Data Structures
`MAX_CMD_SIZE` is the maximum payload plus command header that fits after `GspMsgElement`. `SplitState<C>` is either `Single(C)` or `Split(SplitCommand<C>, ContinuationRecords)`. `SplitCommand<C>` wraps the original command with a truncated first payload. `ContinuationRecords` iterates over remaining payload chunks, each represented by `ContinuationRecord<'a>`.

## Control Flow
`SplitState::new()` compares command size to `MAX_CMD_SIZE`. Large commands allocate buffers for the first payload fragment and the continuation payload, ask the original command to write into both buffers through `SBufferIter`, and return a split state. `CmdqInner::send_command()` sends the first command and then each `ContinuationRecord` with function `ContinuationRecord`.

## Dependencies
The module depends on the command queue traits, GSP firmware message constants, `SBufferIter`, kernel vectors, and fallible allocation.

## Integration Points
`gsp/cmdq.rs` uses this automatically for all `CommandToGsp` implementations. Command authors only provide normal variable-payload writers; splitting is transport-level behavior.

## Risks
Payload splitting assumes the command's variable payload can be pre-rendered into linear buffers before sending. Allocation failures abort command send. If `init_variable_payload()` does not write the entire buffer, the split state returns `EIO`. Continuation ordering must be preserved exactly.

## Test/Build Signals
The embedded KUnit suite `nova_core_gsp_continuation` verifies no-split and multi-continuation cases, expected continuation counts, and byte-for-byte payload preservation.
