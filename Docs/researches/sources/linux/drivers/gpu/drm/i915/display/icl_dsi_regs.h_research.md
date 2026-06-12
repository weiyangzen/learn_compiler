# Research: sources/linux/drivers/gpu/drm/i915/display/icl_dsi_regs.h

## Purpose

`icl_dsi_regs.h` defines Gen11+ DSI, DPHY, command FIFO, transcoder, interrupt, ULPS, timeout, and Alder Lake MIPIO register macros used by the ICL DSI implementation.

## Important APIs and data structures

- Register selector helpers: `_MMIO_DSI(tc, dsi0, dsi1)`, `ICL_DSI_ESC_CLK_DIV(port)`, `ICL_DPHY_ESC_CLK_DIV(port)`, and many `_MMIO_PORT`-based DSI/DPHY register helpers.
- Command-mode registers: `DSI_CMD_FRMCTL`, `DSI_CMD_RXCTL`, `DSI_CMD_TXCTL`, `DSI_CMD_TXHDR`, `DSI_CMD_TXPYLD`, and associated credit, payload, LP transfer, virtual channel, data type, and frame-update bits.
- Link/PHY timing registers: `ICL_DSI_T_INIT_MASTER`, `DPHY_CLK_TIMING_PARAM`, `DSI_CLK_TIMING_PARAM`, `DPHY_DATA_TIMING_PARAM`, `DSI_DATA_TIMING_PARAM`, `DPHY_TA_TIMING_PARAM`, and `DSI_TA_TIMING_PARAM`.
- Transcoder config fields: `DSI_TRANS_FUNC_CONF`, operation modes, TE source, link ready, pixel formats, continuous clock, calibration, blanking packets, and EOTP control.
- Low-power and timeout registers: `DSI_LP_MSG`, `DSI_HSTX_TO`, `DSI_LPRX_HOST_TO`, `DSI_PWAIT_TO`, `DSI_TA_TO`.

## Control flow

This header contains only macros. `icl_dsi.c` uses them in ordered PHY, command, transcoder, ULPS, timeout, and frame-update sequences.

## Dependencies

The file includes `intel_display_reg_defs.h` for MMIO and bitfield helper macros. It relies on display enum values such as transcoder and port numbering being compatible with `_MMIO_TRANS` and `_MMIO_PORT`.

## Integration points

These definitions are the register contract for `icl_dsi.c`. They also bridge generic MIPI DSI concepts like pixel format, command payload, and LP/HS transfer to Intel-specific register fields.

## Risks

- Incorrect field widths or shifts can corrupt adjacent fields in DSI command or timing registers.
- Some masks encode hardware generation differences such as TGL/ADL additions; using them without platform checks could program unsupported bits.
- Command FIFO constants (`MAX_HEADER_CREDIT`, `MAX_PLOAD_CREDIT`) are used for transfer bounds and polling; wrong values affect reliability.

## Test/build signals

- Compile-time coverage validates macro names and field composition.
- Runtime validation is indirect through successful DSI link bring-up, packet transfer, frame updates, ULPS entry, and timeout programming without DSI error interrupts or logs.
