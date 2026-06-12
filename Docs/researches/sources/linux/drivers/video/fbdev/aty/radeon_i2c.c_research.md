# Research: sources/linux/drivers/video/fbdev/aty/radeon_i2c.c

## Purpose

`radeon_i2c.c` provides bit-banged I2C/DDC support for `radeonfb`. It registers four DDC adapters over Radeon GPIO registers and uses them to read EDID blocks from connected displays. The monitor-detection code consumes its probe result to classify connectors as CRT, LCD, DFP, or absent.

## Important APIs and Data Structures

- `struct radeon_i2c_chan` from `radeonfb.h` stores the owning `struct radeonfb_info`, the GPIO/DDC register offset, an `i2c_adapter`, and `i2c_algo_bit_data`.
- GPIO callbacks `radeon_gpio_setscl()`, `radeon_gpio_setsda()`, `radeon_gpio_getscl()`, and `radeon_gpio_getsda()` implement open-drain style bit-banging by manipulating `VGA_DDC_CLK_OUT_EN`, `VGA_DDC_DATA_OUT_EN`, `VGA_DDC_CLK_INPUT`, and `VGA_DDC_DATA_INPUT` in the channel register.
- `radeon_setup_i2c_bus()` configures an adapter with `i2c-algo-bit`, raises SCL/SDA, and registers it through `i2c_bit_add_bus()`.
- Public functions are `radeon_create_i2c_busses()`, `radeon_delete_i2c_busses()`, and `radeon_probe_i2c_connector()`.

## Control Flow

`radeon_create_i2c_busses()` initializes four channels in `rinfo->i2c`: `GPIO_MONID`, `GPIO_DVI_DDC`, `GPIO_VGA_DDC`, and `GPIO_CRT2_DDC`, then calls `radeon_setup_i2c_bus()` for each. The first bus is marked `I2C_CLASS_HWMON` on non-PPC builds.

Each adapter call into the bit algorithm invokes the GPIO callbacks. Setting SCL/SDA high clears the output-enable bit so the line floats high; setting it low enables the output driver. Reads sample the input bits from the same GPIO register.

`radeon_probe_i2c_connector()` indexes `rinfo->i2c[conn - 1]`, calls `fb_ddc_read()`, optionally returns the allocated EDID pointer, and classifies the display. Digital input in EDID byte `0x14` is treated as DFP unless the chip is mobility and `LVDS_GEN_CNTL` shows LVDS on, in which case it is treated as LCD. Analog EDID is treated as CRT; missing EDID returns `MT_NONE`.

`radeon_delete_i2c_busses()` unregisters adapters whose `rinfo` field is non-NULL and clears the field.

## Dependencies

The file depends on `CONFIG_FB_RADEON_I2C` users in the Radeon driver, Linux I2C core, `i2c-algo-bit`, fbdev DDC helpers from `../edid.h`, MMIO access macros from `radeonfb.h`, and GPIO/register constants from `<video/radeon.h>`.

## Integration Points

- `radeon_base.c` calls `radeon_create_i2c_busses()` during PCI probe before monitor probing and `radeon_delete_i2c_busses()` during remove/error unwinding.
- `radeon_monitor.c` calls `radeon_probe_i2c_connector()` to read EDID and choose monitor types.
- EDID memory returned by `fb_ddc_read()` is owned by the caller through `rinfo->mon1_EDID`/`mon2_EDID` and is freed by base probe cleanup/remove or by monitor probing when EDID is ignored.

## Risks

- `radeon_probe_i2c_connector()` assumes `conn` is 1-based and valid; callers must not pass `ddc_none` or out-of-range values.
- `radeon_create_i2c_busses()` ignores individual registration failures, but later probing may still index the adapter slots.
- GPIO bit semantics are inverted for output enable, so cleanup or refactoring can easily break the open-drain behavior.
- EDID classification only distinguishes digital versus analog and uses an LVDS register heuristic for mobility panels; unusual DVI/LVDS routing can be misdetected.
- Adapter deletion uses `rinfo` as the registered marker, not the return code from `i2c_bit_add_bus()`.

## Test and Build Signals

- Build requires I2C and bit-banging headers and should be covered with `CONFIG_FB_RADEON_I2C=y/m`.
- Probe logs identify successful or failed registration for the `monid`, `dvi`, `vga`, and `crt2` busses.
- Runtime signals include successful EDID reads through DDC, correct monitor classification in `radeon_monitor.c`, and clean adapter removal on driver unload.
- Hardware-level validation needs displays connected to DVI, VGA, CRT2, and laptop LVDS paths because register selection and detection heuristics differ per connector.
