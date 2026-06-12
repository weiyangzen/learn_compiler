# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_ddc.c

## Purpose
Implements the first-generation MediaTek HDMI DDC I2C adapter used for EDID transactions.

## Important APIs/Data Structures
`struct mtk_hdmi_ddc` stores the `i2c_adapter`, DDC clock, and MMIO base. The I2C algorithm is `mtk_hdmi_ddc_algorithm`, with `master_xfer` implemented by `mtk_hdmi_ddc_xfer()` and functionality reporting I2C plus SMBus emulation.

## Control Flow
Probe allocates state, gets the `ddc-i2c` clock, maps the register resource, enables the clock, fills adapter metadata, and registers the adapter. Transfers enable SIF hardware, check for a busy trigger bit, program clock division, and process each message as read or write. Reads issue start/address/write phases, then pull up to eight bytes per hardware page with ACK/no-ACK handling. Writes send the address and first data byte, then verify ACK. Every transfer ends with a STOP command.

## Dependencies
Uses I2C core, platform resources, clk, MMIO accessors, polling helpers, and the DDC register layout defined locally. It includes the MediaTek DRM driver header for shared constants or build context.

## Integration Points
The registered adapter is discovered by HDMI common DT parsing through the connector `ddc-i2c-bus` phandle and then used by DRM EDID helpers.

## Risks
The write path only writes `msg->buf[0]`, matching typical EDID offset writes but not arbitrary multi-byte I2C writes. ACK accounting is hardware-specific and can return errors on marginal sinks. Clock stays enabled for adapter lifetime.

## Test/Build Signals
Build requires I2C and platform driver support. Runtime signal is adapter registration named `mediatek-hdmi-ddc` and successful `drm_edid_read_ddc()` transactions without NACK, timeout, or busy-line errors.
