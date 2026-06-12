# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_hdmi_i2c.c

## Purpose
This file implements the internal HDMI DDC I2C adapter used by the legacy sun4i HDMI controller to read EDID and perform DDC transactions when no external DDC bus is supplied.

## Important APIs/Data Structures
- `sun4i_hdmi_i2c_create()` allocates the clock helper, regmap fields, and Linux `i2c_adapter`.
- `sun4i_hdmi_i2c_xfer()` is the adapter `.master_xfer` implementation.
- `xfer_msg()` programs the DDC address, FIFO direction, thresholds, byte count, command, interrupt status, and start bit for one `i2c_msg`.
- `fifo_transfer()` moves FIFO chunks and polls for FIFO request, transfer complete, or error bits.
- Variant-owned `reg_field` descriptors abstract the different sun4i/sun5i/sun6i DDC register layouts.

## Control Flow
Creation first calls `sun4i_ddc_create()` for the DDC clock, allocates all DDC regmap fields from the HDMI variant, then registers an I2C adapter. Each transfer validates message lengths, enables and rates the DDC clock at 100 kHz, resets the DDC controller, enables SCK/SDA, processes each message through the FIFO engine, and disables the clock before returning.

## Dependencies
The code depends on Linux I2C core, clk, regmap-field polling, MMIO FIFO helpers, and shared HDMI register definitions from `sun4i_hdmi.h`.

## Integration Points
The adapter is created by `sun4i_hdmi_bind()` and then used by `sun4i_hdmi_get_modes()` through `drm_edid_read_ddc()`. It shares `struct sun4i_hdmi` state and variant DDC layout with `sun4i_hdmi_enc.c`.

## Risks
Timeouts and FIFO threshold semantics differ by SoC variant, so wrong variant data causes silent EDID failures. Only non-empty messages up to `SUN4I_HDMI_DDC_BYTE_COUNT_MAX` are accepted. Error status handling collapses multiple bus/FIFO/ACK errors into `-EIO`, limiting diagnostics.

## Test/Build Signals
Build signal is successful linkage with the HDMI encoder helper declarations. Runtime signals are successful EDID reads, no DDC timeout logs, stable 100 kHz transfers, and correct fallback behavior when an external `ddc-i2c-bus` is absent.
