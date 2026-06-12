# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_cmd.h

## Purpose
This header defines HNS RoCE mailbox command constants and command-layer prototypes. It is the shared command vocabulary for programming hardware contexts and base-address tables.

## Important APIs/Data Structures
- `HNS_ROCE_MAILBOX_SIZE` fixes mailbox DMA buffers at 4096 bytes.
- `HNS_ROCE_CMD_TIMEOUT_MSECS` sets the event-mode wait timeout to 10 seconds.
- Command enums define BT write/read/destroy commands for QPC, CQC, MPT, SRQC, timers, SCCC, plus context commands for MPT, CQ, QP state transitions, SRQ, and EQ.
- Prototypes expose mailbox submission, mailbox allocation/free, and hardware context create/destroy helpers.

## Control Flow
The header does not execute logic. Its constants drive callers that fill mailbox buffers and call `hns_roce_cmd_mbox()` or the create/destroy wrappers implemented in `hns_roce_cmd.c`.

## Dependencies
The declarations depend on `struct hns_roce_dev` and `struct hns_roce_cmd_mailbox`, both defined in `hns_roce_device.h`. The command numeric values must match firmware/hardware expectations.

## Integration Points
This header is included by resource modules such as CQ and HEM users that need command opcodes. It is also a contract with hardware-specific code that posts mailbox commands and with async event handling that reports command completion.

## Risks
Incorrect opcode values can create, destroy, or modify the wrong hardware context. Adding a new context type requires updates here and in the hardware callback paths that encode mailbox messages.

## Test/Build Signals
Compilation catches missing declarations but not firmware opcode mismatches. Runtime signals include successful hardware context lifecycle operations and absence of command timeout/error counters for normal resource operations.
