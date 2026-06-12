# Research: sources/linux/drivers/misc/mei/hw-txe-regs.h

## Purpose
`hw-txe-regs.h` defines register offsets, bit masks, BAR identifiers, timeouts, and payload sizing for the Intel TXE/SeC MEI hardware backend.

## Important APIs/Data Structures
Important constants include TXE timing values such as `SEC_ALIVENESS_WAIT_TIMEOUT` and `SEC_RESET_WAIT_TIMEOUT`, memory BAR indices `SEC_BAR` and `BRIDGE_BAR`, firmware status offsets `PCI_CFG_TXE_FW_STS0/1`, IPC base-relative registers for input doorbell, input status, host interrupt status/mask, input payload, high-level bridge interrupt registers, readiness and aliveness registers, output payload, and `PAYLOAD_SIZE`. It also defines masks for readiness, aliveness, input-ready, output-doorbell, and interrupt hierarchy status.

## Control Flow
There is no executable flow. `hw-txe.c` uses these constants to implement aliveness handshakes, readiness reset/start, interrupt acknowledgement, input payload writes, output payload reads, and fixed-size host-buffer emulation.

## Dependencies
The header includes `hw.h` for common MEI hardware definitions. It is included by `hw-txe.h`, which is then consumed by `hw-txe.c`.

## Integration Points
TXE backend functions map `SEC_BAR` and `BRIDGE_BAR` through `struct mei_txe_hw::mem_addr`. The constants drive `mei_txe_check_and_ack_intrs()`, `mei_txe_write()`, `mei_txe_read()`, `mei_txe_hw_reset()`, and `mei_txe_hw_start()`.

## Risks
TXE uses a multi-register interrupt hierarchy; incorrect masks can lose readiness, aliveness, or doorbell events. The fixed `PAYLOAD_SIZE` defines the emulated MEI buffer depth and limits message writes. Register definitions must match the TXE hardware specification because there is little runtime validation beyond timeout and readiness checks.

## Test/Build Signals
Build will fail if TXE code references missing constants. Runtime signals include successful aliveness transitions, readiness wait completion, input-ready interrupts, output-doorbell reads, and no repeated `wait for aliveness/readiness failed` logs.
