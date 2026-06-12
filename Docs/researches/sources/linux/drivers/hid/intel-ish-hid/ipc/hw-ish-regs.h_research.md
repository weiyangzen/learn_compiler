# Research: sources/linux/drivers/hid/intel-ish-hid/ipc/hw-ish-regs.h

## Purpose
This header defines the Intel ISH IPC register map, bit fields, doorbell encoding, firmware status bits, and management command constants used by the hardware IPC layer.

## Important APIs/Data Structures
- Register offsets include `IPC_REG_ISH_HOST_FWSTS`, `IPC_REG_HOST_COMM`, `IPC_REG_ISH_RST`, `IPC_REG_HOST2ISH_DRBL`, `IPC_REG_ISH2HOST_DRBL`, message windows, and `IPC_REG_ISH_RMP2`.
- Interrupt and busy bits include CHV/BXT-specific PISR/PIMR layouts, doorbell busy, host-owned message, host ready, and ILUP bits.
- Firmware status constants include `IPC_FWSTS_ILUP`, `IPC_FWSTS_ISHTP_UP`, DMA bits, and `IPC_ISH_IN_DMA`.
- Header macros decode and build IPC doorbell headers: length, protocol, management command, busy state.
- Management protocol constants include `MNG_RX_CMPL_*`, `MNG_RESET_NOTIFY`, `MNG_RESET_NOTIFY_ACK`, and `MNG_SYNC_FW_CLOCK`.

## Control Flow
The header itself is declarative. `ipc.c` uses the macros to read status, test interrupts, build outgoing doorbell values, parse incoming doorbell values, set/clear host readiness, detect firmware readiness, and dispatch management versus ISHTP payloads.

## Dependencies
- Linux integer types and `GENMASK` availability through including files.
- Hardware generation knowledge for CHV versus BXT-style interrupt registers.
- Consumers include `hw-ish.h` and `ipc.c`.

## Integration Points
- Forms the lowest-level ABI between the Linux driver and ISH firmware/hardware registers.
- Doorbell protocol values are consumed by `ishtp_send_msg()` through IPC hardware ops.
- Reset, suspend/resume, DMA enable/disable, and clock sync all rely on these register definitions.

## Risks
- Bitfield macros must match hardware exactly; a wrong shift or mask can corrupt IPC framing or interrupt acknowledgement.
- `IPC_CLEAR_*` macros use XOR-style clearing, which assumes bits are set before clearing.
- CHV and BXT interrupt layouts differ, so callers must select the correct path by PCI device/revision.
- IPC payload size and header length constants bound all transport transfers.

## Test/Build Signals
- Compile-time use across `ipc.c` validates macro names and arithmetic.
- Runtime diagnostics in IPC paths, such as bad length or firmware-ready timeout, are indirect validation of these definitions.
- Platform coverage requires exercising multiple PCI generations because interrupt/status layouts vary.
