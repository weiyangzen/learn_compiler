# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_fw.h

## Purpose

This header defines firmware communication constants, command/response queue structures, command message helpers, and public RCFW lifecycle APIs for the `bng_re` driver.

## Important APIs/Data Structures

- Firmware MMIO constants define BAR regions, mailbox offsets, trigger offsets, doorbell base page shift, and CREQ doorbell length.
- CREQ/CMDQ constants define queue depths, entry sizes, polling budget, cookie range, and blocking command flag.
- `struct bng_fw_cmdqe` is a 16-byte command queue entry.
- `struct bng_re_crsbe` is a 1024-byte command response side-buffer container.
- `struct bng_re_cmdq_mbox` describes mapped command mailbox registers.
- `struct bng_re_cmdq_ctx` stores the CMDQ HWQ, mailbox, flags, waitqueue, and sequence number.
- `struct bng_re_creq_ctx` stores the CREQ HWQ, doorbell info, stats, tasklet, ring ID, MSI-X vector, IRQ state, and IRQ name.
- `struct bng_re_crsqe` tracks an outstanding command by cookie: response pointer, request size, free-slot snapshot, opcode, waiter liveness, and in-use state.
- `struct bng_re_rcfw` is the full firmware channel context.
- `struct bng_re_cmdqmsg` packages a request, response, side buffer, sizes, and blocking flag for submission.
- Inline helpers prepare commands, fill messages, compute CMDQ pages/slots, and convert byte command sizes to 16-byte firmware units.

## Control Flow

The inline command helpers are used before submission: `bng_re_rcfw_cmd_prep()` sets opcode and command byte size, `bng_re_fill_cmdqmsg()` bundles the message, `bng_re_get_cmd_slots()` determines required CMDQ entries, and `bng_re_set_cmd_slots()` rewrites command size fields into firmware units while returning the original byte count to copy into queue entries.

## Dependencies

The header depends on `bng_tlv.h` for TLV command detection and size fields, and on firmware HSI types such as `cmdq_base`, `creq_base`, `creq_qp_event`, and doorbell constants included transitively in implementation files. It also depends on `bng_res.h` types for register descriptors, HWQs, and doorbell info.

## Integration Points

`bng_fw.c` implements the declared lifecycle and send APIs. `bng_dev.c` uses allocation/enable/init/deinit/disable/free during probe and remove. Slow-path command files use command prep/fill helpers and `bng_re_rcfw_send_message()` to communicate with firmware.

## Risks

The size conversion helpers mutate request command-size fields, so callers must compute required slots before calling `bng_re_set_cmd_slots()`. TLV and non-TLV commands follow different sizing conventions. Queue depth, cookie mask, and command-entry size must match firmware expectations or cookie reuse and queue accounting can break. The duplicate `BNG_FW_CREQ_ENTRY_POLL_BUDGET` definition is harmless only because both values match.

## Test/Build Signals

Compiler coverage checks structure field use against implementation and firmware HSI headers. Runtime validation appears through successful command submission/completion, correct handling of TLV and non-TLV requests, and firmware init/deinit operations. ABI mismatches would show as firmware command failures, queue corruption, or missing completions.
