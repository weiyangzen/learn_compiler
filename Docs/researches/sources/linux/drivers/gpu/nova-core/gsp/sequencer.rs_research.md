# Research: sources/linux/drivers/gpu/nova-core/gsp/sequencer.rs

## Purpose

This file implements the pre-Hopper GSP CPU sequencer. It receives a firmware-provided command stream from the GSP command queue, decodes each command, and performs BAR0 register operations plus Falcon core control needed to resume the GSP boot flow.

## Important APIs/Data Structures

- `GspSequence` stores the command count/index and command bytes received from firmware.
- `MessageFromGsp for GspSequence` binds the message to `fw::MsgFunction::GspRunCpuSequencer`.
- `GspSeqCmd` enumerates supported commands: register write/modify/poll/store, microsecond delay, core reset/start/wait/resume.
- `GspSeqIter` walks the raw command buffer, decodes variable-size commands, and reports parse errors.
- `GspSequencerParams` packages BAR0, GSP/SEC2 Falcon references, DMA handle, bootloader version, and device logging.
- `GspSequencer::run()` receives the sequence, iterates commands, and executes them.

## Control Flow

- `GspSequencer::run()` loops on `cmdq.receive_msg::<GspSequence>()`, ignoring `ERANGE` until the expected message is received or a real error occurs.
- The received side-buffer fragments are flushed into a contiguous `KVec<u8>`.
- `GspSeqIter::next()` copies each command into a fixed-size buffer, zero-padding a short tail, and calls `GspSeqCmd::new()`.
- Each decoded command dispatches to a payload-specific `run()` method or Falcon operation.
- `CoreResume` resets GSP, writes the LibOS DMA handle to mailboxes, starts SEC2, waits for GSP reload completion, checks SEC2 mailbox errors, writes the OS version, and verifies the GSP RISC-V core is active.

## Dependencies

- GSP command queue traits and timeouts from `crate::gsp::cmdq`.
- Firmware payload wrappers and opcode decoding from `crate::gsp::fw`.
- `Bar0` MMIO access and Falcon methods for GSP/SEC2 core operations.
- `SBufferIter` for discontiguous message payload collection.
- Kernel polling and sleep helpers for register polling and delays.

## Integration Points

- The GSP boot sequence calls this after firmware asks the host to run CPU-side sequencer commands.
- Register command payloads interact with the typed BAR0 access layer rather than directly mapping hardware.
- Falcon boot code depends on the final `CoreResume` path to transition SEC2 and GSP-RM into the resumed state.

## Risks

- Parse errors inside `GspSeqIter::next()` currently log and return `None`, which can stop iteration without propagating an error to `GspSequencer::run()`.
- The sequencer trusts `cmd_index` as the total command count; a mismatched count and byte buffer can skip trailing data or stop early.
- `RegModify` writes `(old & !mask) | val`, so callers must provide already-masked `val` fields.
- `RegStore` only reads and discards the value, so firmware expectations around saved register state are not yet implemented.
- Hardware timeouts and mailbox checks are critical; failures here can leave the GPU in a partially booted state.

## Test/Build Signals

- Rust compilation checks payload field accessors and Falcon API compatibility.
- Unit-style tests could feed synthetic command bytes into `GspSeqIter` to validate sizing and error propagation.
- Runtime signals are GSP boot logs, successful reload completion, zero SEC2 mailbox errors, and active RISC-V status.
- Timeout paths in `RegPoll`, `CoreWaitForHalt`, and `CoreResume` should be observable in boot diagnostics.
