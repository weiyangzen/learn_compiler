# Research: sources/linux/drivers/scsi/arm/acornscsi.h

## Purpose
Defines the private hardware register map, protocol phases, transfer-state enums, debug status history, and `AS_Host` state container used by the AcornSCSI WD33C93A/DMAC driver.

## Important APIs/Data Structures
The file declares SBIC register indexes and bit fields (`SBIC_OWNID`, `SBIC_CTRL`, `SBIC_SYNCHTRANSFER`, `SBIC_CMND`, `SBIC_ASR`, and command constants such as `CMND_XFERINFO`). It also defines DMAC registers and control bits for channel, transfer count/address, mode, mask, and status handling. Important enums include `phase_t`, `intr_ret_t`, `dmadir_t`, `syncxfer_t`, `cmdtype_t`, and `datadir_t`. `struct status_entry` plus `ADD_STATUS()` implement a circular per-target diagnostic history. `AS_Host` aggregates the `Scsi_Host`, current/original commands, mapped register bases, current SCSI phase, reselect identity, active `scsi_pointer`, outgoing `MsgQueue_t`, queue stats, issue/disconnected queues, per-device sync/disconnect state, busy-LUN bitmap, DMA bookkeeping, card page register state, and status history.

## Control Flow
This header has no executable control flow, but it defines the state transitions and fields that `acornscsi.c` mutates. Commands move through `phase_t` values such as `PHASE_CONNECTING`, `PHASE_MSGOUT`, `PHASE_DATAIN`, `PHASE_STATUSIN`, `PHASE_DONE`, and `PHASE_DISCONNECT`. Interrupt handlers report their next scheduling action through `intr_ret_t`. DMA setup/cleanup chooses `DMA_OUT` or `DMA_IN`, while sync negotiation moves through `SYNC_NEGOCIATE`, `SYNC_SENT_REQUEST`, and terminal sync/asynchronous states.

## Dependencies
Includes local `queue.h` and `msgqueue.h` after defining protocol enums. It relies on Linux SCSI data types such as `struct Scsi_Host`, `struct scsi_cmnd`, and `struct scsi_pointer`, which are included by the C file before this header.

## Integration Points
`AS_Host` is allocated as SCSI host private data by `acornscsi_probe()`. Register constants are consumed by the SBIC/DMAC access helpers, reset path, interrupt state machine, DMA setup, and proc diagnostics. Queue and message members bind the AcornSCSI driver to shared local queue/message helpers.

## Risks
The header exposes many raw bit constants with hardware-specific semantics, so wrong combinations can change SBIC/DMAC behavior silently. `ADD_STATUS()` assumes a local variable named `host`, making it context-sensitive. The busy-LUN bitmap is dimensioned for 64 LUN slots, matching target/LUN arithmetic in the driver; changing SCSI addressing assumptions would require care.

## Test/Build Signals
Build signals are successful inclusion by `acornscsi.c` with all SCSI and local queue types visible. Runtime validation is indirect: reset uses SBIC/DMAC constants correctly, phase/status logging wraps cleanly, DMA fields track transfers, and per-device sync state matches observed negotiation.
