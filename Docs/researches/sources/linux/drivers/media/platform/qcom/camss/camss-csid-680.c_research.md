# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-680.c

## Purpose

This file implements CSID hardware operations for Titan 680-era Qualcomm CAMSS blocks. It configures top I/O path routing, CSI-2 RX, RDI streams, register-update notifications, buffer-done IRQ handling, reset, and exposes `csid_ops_680`.

## Important APIs/Data Structures

- Register macros cover top I/O path config, reset/IRQ commands, RUP update command, CSI2 RX IRQs, RDI IRQs, buffer-done IRQs, and RDI configuration blocks.
- `__csid_configure_top()` selects internal CSID and output IFE paths.
- `__csid_configure_rx()` programs lane count, lane assignment, PHY select, ECC, VC mode, complete stream, MISR, and clock gating.
- `__csid_configure_rdi_stream()` writes data type, VC, DT ID, decode format, timestamp, drop/crop/subsample defaults, and enable state per RDI.
- `csid_subdev_reg_update()` manages pending register-update bits used by downstream devices.

## Control Flow

- Stream configure calls top routing, then loops over enabled virtual channels and programs RDI stream, RX block, and RDI halt/resume control.
- Reset arms top IRQ reset completion, configures reset mode/location, asserts hardware/software/IRQ reset command, and waits for completion.
- ISR clears top, CSI2 RX, buffer-done, and per-RDI IRQs. RUP-done clears pending reg-update bits; buffer-done calls into CAMSS common handling for downstream completion.
- `reg_update` ops allow other CAMSS subdevices to request or clear RDI register updates.

## Dependencies

- Depends on `camss-csid.h` for shared CSID state and `camss.h` for CAMSS callbacks such as buffer completion.
- Uses gen2-style format constants through included headers in the implementation.
- Relies on common `csid_is_lite()` for offset selection and common CSID power/link setup.

## Integration Points

- Common CSID code calls this operation table for SoCs whose resources select `csid_ops_680`.
- Interfaces with VFE/IFE through top path config and buffer-done notification.
- Uses common media source-pad-to-RDI mapping and format negotiation.

## Risks

- Register offsets differ for lite versus non-lite blocks; `csid_is_lite()` must match SoC resource data.
- Buffer-done IRQ handling is part of frame completion coordination with VFE; missed or misrouted IRQ bits can stall capture.
- Register-update bit bookkeeping must be cleared only when hardware reports RUP done.

## Test/Build Signals

- Build should resolve `csid_ops_680` and CAMSS buffer-done symbols in the aggregate object.
- Runtime tests should cover reset completion, multiple enabled RDI streams, lite and non-lite variants, register-update notification, and buffer-done handoff to downstream CAMSS code.
