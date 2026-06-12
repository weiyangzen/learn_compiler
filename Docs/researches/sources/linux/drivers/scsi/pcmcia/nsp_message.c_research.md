# Research: sources/linux/drivers/scsi/pcmcia/nsp_message.c

## Purpose
`nsp_message.c` implements message-in and message-out helpers for the 16-bit PCMCIA NinjaSCSI driver. It is included directly by `nsp_cs.c` and handles the chip quirk where additional message bytes may arrive without another phase-change interrupt.

## Important APIs/Data Structures
- `nsp_message_in()` reads message bytes into `nsp_hw_data.MsgBuffer` and records `MsgLen`.
- `nsp_message_out()` sends `MsgBuffer` bytes using `nsp_xfer()`.
- Both functions use `nsp_expect_signal()` to poll for additional REQ assertions in the same message phase.

## Control Flow
Message-in loops up to `MSGBUF_SIZE`: it reads `SCSIDATAIN`, asserts ACK in `SCSIBUSCTRL`, waits for REQ negation, stores the byte, deasserts ACK, then polls for another MESSAGE IN REQ. Message-out repeatedly calls `nsp_xfer()` for MESSAGE OUT and polls for another outgoing request until the original length is exhausted or the target stops requesting bytes.

## Dependencies
The file depends on `nsp_cs.c` context, including `nsp_hw_data`, `nsp_index_read/write()`, `SCSIDATAIN`, `SCSIBUSCTRL`, `SCSI_ACK`, bus phase macros, debug macros, and signal wait helpers.

## Integration Points
`nsp_cs.c` includes this file before `nspintr()`. The interrupt handler calls `nsp_message_out()` after constructing IDENTIFY/SDTR messages and `nsp_message_in()` during MESSAGE IN phase before interpreting status, command-complete, disconnect, or SDTR messages.

## Risks
- The helper polls in interrupt-driven flow to work around missing phase-change interrupts, so long target delays can affect interrupt latency.
- `nsp_message_out()` initializes `len` once and decrements it per loop even though `nsp_xfer()` itself consumes the full current message buffer; this relies on target signaling behavior.
- Message buffer capacity is fixed at 20 bytes.

## Test/Build Signals
Build validation occurs through inclusion in `nsp_cs.c`. Runtime signals include correct IDENTIFY and SDTR exchange, command-complete message capture, no message buffer overrun, and absence of "msgout: xfer short" warnings.
