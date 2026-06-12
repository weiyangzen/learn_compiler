# Research: sources/linux/drivers/video/fbdev/savage/savagefb-i2c.c

## Purpose
`savagefb-i2c.c` adds DDC2 monitor probing support for the Savage framebuffer driver. It implements bit-banged I2C GPIO callbacks over Savage/ProSavage/Savage2000 VGA or MMIO serial registers, registers an I2C adapter, reads EDID through fbdev DDC helpers, and tears the adapter down on remove.

## Important APIs and Data Structures
- `struct savagefb_i2c_chan` from `savagefb.h` stores the adapter, bit algorithm data, register offset, MMIO base, and backpointer to `struct savagefb_par`.
- `savage4_gpio_*()` read/write 32-bit MMIO serial registers for Savage2000-style DDC.
- `prosavage_gpio_*()` read/write VGA CRTC serial registers through `VGArCR()`/`VGAwCR()`.
- `savage_setup_i2c_bus()` initializes `i2c_adapter` and `i2c_algo_bit_data`, raises SCL/SDA, and calls `i2c_bit_add_bus()`.
- Public entry points are `savagefb_create_i2c_busses()`, `savagefb_delete_i2c_busses()`, and `savagefb_probe_i2c_connector()`.

## Control Flow
- Driver probe calls `savagefb_create_i2c_busses()` when `CONFIG_FB_SAVAGE_I2C` is enabled.
- The create function selects register and GPIO callback implementations by chipset: ProSavage/Twister use `CR_SERIAL2`, Savage4 chooses `CR_SERIAL1` or `CR_SERIAL2`, Savage2000 uses MMIO `MM_SERIAL1`, and unsupported chips disable the channel by clearing `par`.
- `savage_setup_i2c_bus()` registers the bit-banged bus only when the channel has a valid parent.
- EDID probing first tries `fb_ddc_read()` on the registered adapter and falls back to firmware EDID via `fb_firmware_edid()`.
- Remove/error paths call `savagefb_delete_i2c_busses()` to unregister the adapter if one was registered.

## Dependencies
- Depends on Linux I2C core, `i2c-algo-bit`, fbdev DDC/firmware EDID helpers, PCI device parentage, and Savage private MMIO/VGA helpers from `savagefb.h`.
- Requires the main driver to have mapped MMIO and initialized `par->chip` before bus creation.

## Integration Points
- Integrated into `savagefb.o` only when `CONFIG_FB_SAVAGE_I2C` is enabled by the Makefile.
- Feeds EDID data into `savagefb_driver.c`, where monspecs and modelists are built for mode selection.
- Adapter lifetime is owned by the framebuffer device probe/remove flow.

## Risks
- Chip/register selection is hardware-specific; choosing the wrong serial register can fail EDID reads or perturb unrelated VGA state.
- `strcpy()` copies the adapter name into the fixed adapter name field; the current constant name is small, but future names should remain bounded.
- DDC failure is non-fatal and falls back to firmware or default modes, so display mode quality may degrade silently.
- GPIO callbacks do posted-write flushes only on the MMIO path; CRTC path behavior relies on VGA I/O ordering.

## Test and Build Signals
- Build requires `CONFIG_FB_SAVAGE_I2C` and I2C bit-bang support.
- Probe logs should show `I2C bus SAVAGE DDC2 registered` for supported chipsets.
- Functional signals include successful EDID read, populated `info->monspecs`, and mode selection matching the attached monitor.
- Unsupported chips should skip adapter registration cleanly without failing the main framebuffer probe.
