# Research: sources/linux/drivers/scsi/qlogicpti.h

## Purpose

This header defines the hardware register map, mailbox protocol, queue entry layouts, status codes, and software-private state for the QLogic/PTI SBUS SCSI driver. It is the contract between `qlogicpti.c`, firmware queue memory, and adapter registers.

## Important APIs/Data Structures

- Register offsets: SBUS control/status/semaphore registers, DMA control registers, mailbox registers, CPU/RISC control registers, and host control register offsets.
- Queue sizing macros: `QLOGICPTI_REQ_QUEUE_LEN`, `RES_QUEUE_LEN`, `QUEUE_ENTRY_LEN`, pointer wrap macros, and `QLOGICPTI_MAX_SG()`.
- Firmware queue entries: `Entry_header`, `Command_Entry`, `Ext_Command_Entry`, `Continuation_Entry`, `Marker_Entry`, and `Status_Entry`.
- Protocol flags and statuses: entry types, command control flags, marker modifiers, completion statuses (`CS_*`), state flags (`SF_*`), status flags (`STF_*`), mailbox commands (`MBOX_*`), and async events.
- Parameter structs: `host_param` and `dev_param` store adapter-wide and target-specific firmware settings.
- `struct qlogicpti`: complete driver instance state, including register mappings, coherent queues, queue pointers, command slots, firmware revision, platform device, IRQ, SCSI ID, board capabilities, target parameters, status register state, and flags.
- `for_each_qlogicpti()`: iteration macro over the global adapter chain declared in the C file.

## Control Flow

The header itself does not execute, but its ring pointer macros and entry layouts drive command and interrupt control flow in `qlogicpti.c`. Queue pointers wrap by masking against power-of-two-minus-one lengths. Endianness conditionals in entry structs arrange byte fields to match firmware expectations on big- and little-endian builds.

## Dependencies

The header assumes Linux integer types, `dma_addr_t`, `struct platform_device`, `struct Scsi_Host`, and `struct scsi_cmnd` availability in consumers. It also assumes firmware and hardware interpret 64-byte queue entries with the layouts defined here.

## Integration Points

- `qlogicpti.c` uses the register offsets with SBUS read/write helpers.
- Firmware consumes request queue entries and produces status entries matching these structs.
- The SCSI midlayer is represented by `struct scsi_cmnd *cmd_slots[]` and `struct Scsi_Host *qhost`.
- Open Firmware/platform integration is represented by `struct platform_device *op` and PROM node fields.
- DMA integration is represented by CPU and DVMA queue pointers plus `struct dataseg` descriptors.

## Risks

- Any layout change in queue entry structs can break the firmware ABI.
- Endianness-specific field ordering is subtle; incorrect compiler assumptions or padding changes would corrupt entries.
- Queue sizes must remain power-of-two-minus-one values for pointer wrap macros to work.
- `cmd_slots` stores command pointers by firmware handle index; incorrect bounds or stale indexes can cause wrong command completion.
- Hardware register constants are untyped macros, so accidental misuse is only caught through testing or code review.

## Test/Build Signals

- Build signals include structure definitions compiling on target architectures and no padding/alignment warnings from queue entry usage.
- Runtime validation comes from firmware accepting initialized queues, executing command entries, and returning parsable status entries.
- Stress tests with many scatter-gather segments exercise `QLOGICPTI_MAX_SG()` and continuation entry layout.
