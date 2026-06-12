# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_i2c.c

## Purpose
Provides an I2C adapter backed by the HDMI DDC hardware engine. This adapter is used for EDID reads and HDCP DDC transactions over the HDMI connector.

## Important APIs and Data Structures
`struct hdmi_i2c_adapter` embeds `struct i2c_adapter` and stores the owning `struct hdmi`, a cached `sw_done` flag, and a wait queue. Public APIs are `msm_hdmi_i2c_init()`, `msm_hdmi_i2c_destroy()`, and `msm_hdmi_i2c_irq()`. The adapter exposes `msm_hdmi_i2c_xfer()` and `msm_hdmi_i2c_func()` through `struct i2c_algorithm`.

## Control Flow
`msm_hdmi_i2c_xfer()` clamps the message count to four hardware transactions, resumes runtime PM, initializes the DDC controller, clears old interrupts, writes address/data bytes and transaction descriptors into HDMI DDC registers, starts the engine, waits for `sw_done`, checks NACK status, and copies read data from the DDC FIFO. The IRQ path calls `sw_done()` and wakes the wait queue when the hardware reports software completion. Initialization allocates the wrapper, fills the I2C adapter fields, and registers with `i2c_add_adapter()`.

## Dependencies
Depends on HDMI register helpers from `hdmi.h`, runtime PM on `hdmi->pdev->dev`, I2C core APIs, wait queues, DRM device logging, and bitfield macros such as `FIELD()`. Hardware behavior is limited by `MAX_TRANSACTIONS` and the DDC FIFO/index model.

## Integration Points
The resulting adapter is stored by HDMI code and consumed by DRM EDID helpers and by `hdmi_hdcp.c` DDC helpers. The top-level HDMI IRQ handler must dispatch DDC interrupts to `msm_hdmi_i2c_irq()`.

## Risks
Messages beyond four are silently ignored by `num = min(num, MAX_TRANSACTIONS)`, which is valid for expected DDC patterns but surprising for generic I2C users. Timeout and NACK handling can return partial transaction counts. The transfer warns if HDMI is not enabled but continues, so callers must manage HDMI power state. Correct indexing of read data depends on hardware FIFO semantics, including discarding the first byte after index setup.

## Test and Build Signals
Build coverage requires I2C and HDMI support. Runtime signals include successful EDID reads, HDCP DDC reads/writes, no `DDC timeout` warnings, and correct wakeups from IRQ-driven completion. Negative tests should exercise NACKs, timeout without IRQ, multi-message EDID offset/read transactions, and runtime PM failures.
