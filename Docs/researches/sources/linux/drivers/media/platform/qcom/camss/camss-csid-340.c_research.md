# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-340.c

## Purpose

This file implements CSID hardware operations for the Qualcomm Titan 340-style CSI decoder block. It programs CSI-2 RX lane mapping, RDI streams, reset handling, IRQ clearing, and exposes the `csid_ops_340` operation table.

## Important APIs/Data Structures

- Register macros cover reset strobes, top IRQ status/mask/clear/command, CSI2 RX config, RDI config, and RDI control.
- `__csid_configure_rx()` writes lane count, lane assignment, PHY ID, PHY type, ECC correction, MISR, and clock-gating state.
- `__csid_configure_rdi_stream()` maps a virtual channel to RDI config, data type, decode format, DT ID, and enable state.
- `csid_reset()`, `csid_isr()`, and `csid_configure_stream()` populate `struct csid_hw_ops`.

## Control Flow

- On stream configuration, the file iterates enabled virtual channels from `csid->phy.en_vc`, configures the RDI stream, configures the CSI2 receiver, and resumes or halts the RDI at frame boundary.
- Reset clears/masks top IRQ state, writes reset strobes, and waits on `csid->reset_complete` with `CSID_RESET_TIMEOUT_MS`.
- The ISR clears top IRQ, CSI2 RX IRQ, and each enabled RDI IRQ. A reset-done bit completes the reset wait.
- Test pattern configuration is a no-op beyond returning success; subdev init is empty.

## Dependencies

- Depends on `camss-csid.h` for `struct csid_device`, format helpers, and operation table definitions.
- Uses `camss-csid-gen2.h` decode/plain format constants for RDI programming.
- Uses completion, MMIO, IRQ, and kernel bit helpers.

## Integration Points

- Referenced through resource tables as `csid_ops_340` and called by common `camss-csid.c`.
- Uses common format metadata from `csid_get_fmt_entry()` to derive CSI-2 data type and decode format.
- RDI pads are mapped by convention: source pad 1 is RDI0, source pad 2 is RDI1, and so on.

## Risks

- Correct `csid_is_lite()` behavior affects register offsets and RDI addressing on this hardware family.
- Reset completion depends on the IRQ being enabled before reset and on the reset-done bit being unmasked.
- If enabled VC bits do not match active media links, the driver can program the wrong RDI channels or leave expected ones disabled.

## Test/Build Signals

- Build should resolve `csid_ops_340` into the CAMSS aggregate object.
- Runtime signals include successful `s_power` reset, hardware version read from common code, and interrupt completion for reset and enabled RDI channels.
- Streaming tests should cover one or more enabled source pads, lane count/lane assignment programming, and reset timeout handling.
