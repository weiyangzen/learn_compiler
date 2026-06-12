# Research: sources/linux/drivers/media/i2c/tda1997x_regs.h

## Purpose

This header defines register offsets, page-based address constants, bit masks, and field values for the NXP TDA1997x HDMI receiver driver. It supplies the hardware vocabulary used by `tda1997x.c` for receiver setup, EDID/HPD, video-output formatting, timing detection, audio routing, interrupt demultiplexing, and HDCP/AFE support.

## Important APIs/Data Structures

- Page `0x00` macros cover general control, input/HPD/termination, interrupt flag/mask registers, 5V detection, measured video timing registers, audio output, VDP/VHREF/output formatter, and video-port controls.
- HDMI information pages define packet flags, deep-color/audio flags, and infoframe packet addresses such as `AVI_IF`, `AUD_IF`, `SPD_IF`, and vendor-specific infoframes.
- EDID page macros define the two 128-byte EDID windows plus checksum and source physical-address helper locations.
- AFE, HDCP, test, HDMI control, MTP, and CEC-side power/control register macros support chip initialization and interrupt handling.
- Bit definitions include top-level interrupt sources (`INTERRUPT_*`), per-module interrupt masks (`MASK_*`), HPD/5V flags, VDP/output-format fields, audio configuration fields, reset bits, HDMI/HDCP mode bits, and timing/rate constants.

## Control Flow

- The header contains no executable functions. Its definitions are consumed by `tda1997x.c` during register reads/writes.
- Probe and core initialization use power, clock, MTP, EQ, interrupt mask, HDCP, HDMI, VDP, audio, video-port, and EDID macros.
- Interrupt handlers use top-level `INTERRUPT_*` flags and per-module `MASK_*` bits to decide which status registers to clear and which state to update.
- Format and timing code uses VHREF, formatter, pixel clock, blanking, and measured-timing masks to configure output and produce V4L2 DV timing data.

## Dependencies

- The header expects `BIT()` to be available from included kernel headers in its C consumers.
- It is directly included by `tda1997x.c`.
- It is tightly coupled to the TDA1997x page-select access model used by `io_read()`/`io_write()`.

## Integration Points

- `tda1997x.c` relies on these register definitions for all hardware access, including primary receiver I2C transactions and secondary CEC-client power/timing writes.
- Device-tree-derived output options are translated into this header's video-output field values.
- V4L2 controls, EDID operations, source-change events, ASoC audio setup, and log-status reporting all ultimately read or write registers named here.

## Risks

- The TDA1997x uses paged register access; incorrect high-byte page values or offsets can read/write the wrong register after page switching.
- Several masks use active-low or write-to-clear semantics. Reusing them without matching the hardware semantics can invert interrupt masks or clear pending status unexpectedly.
- Width-sensitive timing registers are split across 8-, 16-, and 24-bit reads in `tda1997x.c`; wrong masks such as `MASK_VPER`, `MASK_HPER`, or sync polarity bits would corrupt DV timing calculations.
- Audio and video output field macros are board-wiring sensitive; wrong constants can drive invalid pins or clocks even if the driver compiles.

## Test/Build Signals

- Build signal: `tda1997x.c` compilation validates that all referenced register and bit macros exist and are type-compatible with kernel bit operations.
- Probe signal: core initialization touches many macro groups, so a successful probe and chip identification cover general, CEC-side, interrupt, AFE, HDMI, and output definitions.
- Runtime signal: source-change IRQs, EDID set/get, `.query_dv_timings`, infoframe parsing, and audio configuration collectively exercise most register groups.
- Debug signal: `.log_status` output should show coherent cable/HPD state, timings, color-space, audio, and infoframe data if offsets and masks align with hardware.
