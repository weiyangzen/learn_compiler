# Research: sources/linux/drivers/gpu/drm/tegra/dpaux.h

## Purpose

`dpaux.h` defines the Tegra DPAUX register map and bit fields used by `dpaux.c` to implement DisplayPort AUX transactions, HPD interrupts, pad mode switching, and pad power control.

## Important APIs and Data Structures

- Register offset macros cover AUX interrupt enable/status, AUX write/read FIFOs, AUX address/control/status, sink status registers, HPD timing configuration, pad control, hybrid spare, and scratch registers.
- Control bit macros encode transaction request, native AUX and I2C commands, MOT variants, address-only transactions, command length, HPD status, reply type, AUX errors, HPD timing, pad drive values, I2C input receivers, AUX receiver, mode select, and pad power-down.
- There are no C structs or functions in this header; it is a pure hardware-definition header.

## Control Flow

The macros are consumed by `dpaux.c` during probe, transfer, IRQ, pad mux, and runtime control. A typical transfer writes `DPAUX_DP_AUXADDR`, prepares `DPAUX_DP_AUXCTL`, writes FIFO data through `DPAUX_DP_AUXDATA_WRITE()`, sets `DPAUX_DP_AUXCTL_TRANSACTREQ`, waits for `DPAUX_INTR_AUX_DONE`, reads `DPAUX_DP_AUXSTAT`, and optionally drains `DPAUX_DP_AUXDATA_READ()`.

## Dependencies

This header has no includes and relies on standard integer constant semantics. The implementation file provides the MMIO accessors and includes any Linux or DRM dependencies.

## Integration Points

- Included only by the DPAUX controller implementation in this subset.
- Encodes the hardware contract used by DRM DP AUX helper callbacks, HPD state detection, and pinctrl mux operations.
- Its mode bits are shared by DP and HDMI/DDC use cases because DPAUX pads can be configured as AUX or I2C.

## Risks

- Register offsets are expressed as word offsets, matching the `offset << 2` access pattern in `dpaux.c`; using them with byte-addressed helpers would access the wrong registers.
- Error and reply bit masks are interpreted directly in the transfer path; incorrect masks can turn sink NACK/DEFER or transport errors into false success.
- Pad drive constants are parameterized from SoC data; the bit fields must remain aligned with each SoC's TRM.

## Test and Build Signals

Compilation validates macro availability for `dpaux.c`. Runtime validation is visible through successful AUX transactions, correct HPD detection via `DPAUX_DP_AUXSTAT_HPD_STATUS`, working pad mux transitions between I2C/AUX/off, and absence of transport timeouts or RX/sink/no-stop errors.
