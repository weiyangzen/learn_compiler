# Research: sources/linux/drivers/gpu/drm/display/drm_scdc_helper.c

## Purpose

This file implements helpers for HDMI 2.0 Status and Control Data Channel access over the DDC I2C bus. It provides generic SCDC block read/write helpers and connector-level helpers for scrambling status, scrambling enable, and high TMDS clock ratio control.

## Important APIs/Data Structures

- `drm_scdc_read()` reads a block from SCDC slave address `0x54` using an offset write followed by an I2C read.
- `drm_scdc_write()` writes an offset plus payload to the SCDC slave address.
- `drm_scdc_get_scrambling_status()` reads `SCDC_SCRAMBLER_STATUS` and tests `SCDC_SCRAMBLING_STATUS`.
- `drm_scdc_set_scrambling()` updates `SCDC_SCRAMBLING_ENABLE` in `SCDC_TMDS_CONFIG`.
- `drm_scdc_set_high_tmds_clock_ratio()` updates `SCDC_TMDS_BIT_CLOCK_RATIO_BY_40` in `SCDC_TMDS_CONFIG` and waits after programming.
- Register constants and `drm_scdc_readb()`/`drm_scdc_writeb()` come from the SCDC helper header.

## Control Flow

- Raw reads build two `struct i2c_msg` entries: one to write the register offset and one to read the requested bytes. Any short transfer returns `-EPROTO`.
- Raw writes allocate a temporary buffer containing the offset followed by caller data, send one I2C message, free the buffer, and reject short transfers with `-EPROTO`.
- Connector helpers use `connector->ddc` as the I2C adapter and log failures with connector identity at KMS debug level.
- Scrambling and TMDS-ratio setters first read the TMDS config register, modify the relevant bit while preserving other bits, then write the register back.
- The high TMDS clock ratio setter sleeps for 1 to 2 ms after a successful write to satisfy HDMI timing requirements.

## Dependencies

- SCDC register definitions are provided by `<drm/display/drm_scdc_helper.h>`.
- I2C transfer APIs come from `<linux/i2c.h>`.
- Connector DDC access and logging use DRM connector, device, and print headers.
- Memory allocation for writes uses `kmalloc()`/`kfree()`, and post-ratio delay uses `usleep_range()`.

## Integration Points

- HDMI 2.0 source drivers call these helpers when enabling or restoring modes that require scrambling or a 1/40 TMDS bit-clock ratio.
- The DDC adapter is shared with EDID access, so connector setup must provide a valid `connector->ddc`.
- Hotplug handling outside this file must restore SCDC state after disconnects or sink power transitions, as noted in the file-level documentation.
- HDMI mode-setting code typically coordinates these helpers with TMDS clock computation and sink EDID SCDC capabilities.

## Risks

- The helper returns boolean success for connector-level setters, which loses detailed I2C errno information after logging.
- SCDC state can be lost on physical disconnect or sink power cycling; drivers must actively restore it during detect or modeset flows.
- Raw write uses `void *` byte arithmetic on the allocated buffer, relying on compiler support common in the kernel.
- Read-modify-write sequences are not protected against concurrent SCDC users; higher-level driver serialization should prevent conflicting updates.
- Calling these helpers without a valid DDC adapter will fail through I2C access paths and may only be visible in debug logs.

## Test/Build Signals

- Build signal: the file depends on DRM SCDC constants, I2C APIs, and connector logging support.
- I2C signal: block read/write should return 0 only when the expected number of I2C messages complete; short transfers should produce `-EPROTO`.
- Runtime signal: enabling scrambling should set `SCDC_SCRAMBLING_ENABLE`, and status reads should observe `SCDC_SCRAMBLING_STATUS` on cooperative sinks.
- Timing signal: high TMDS clock ratio changes should include the post-write 1 to 2 ms delay before dependent hardware programming continues.
