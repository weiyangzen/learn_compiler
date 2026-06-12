# Research: sources/linux/drivers/video/fbdev/riva/rivafb-i2c.c

## Purpose
`rivafb-i2c.c` implements bit-banged I2C/DDC support for the RIVA framebuffer driver. It creates up to three DDC buses backed by VGA indexed GPIO registers, probes them for EDID blocks, and tears them down during error handling or driver removal.

## Important APIs/Data Structures
The exported local-driver APIs are `riva_create_i2c_busses()`, `riva_delete_i2c_busses()`, and `riva_probe_i2c_connector()`. The key data structure is `struct riva_i2c_chan`, which holds the owning `riva_par`, DDC register base, `i2c_adapter`, and `i2c_algo_bit_data`. GPIO callbacks `riva_gpio_setscl()`, `riva_gpio_setsda()`, `riva_gpio_getscl()`, and `riva_gpio_getsda()` implement the bit operations required by `i2c-algo-bit`.

## Control Flow
`riva_get_EDID_i2c()` in `fbdev.c` unlocks the hardware and calls `riva_create_i2c_busses()`. Creation initializes three channels at DDC bases `0x36`, `0x3e`, and `0x50`, raises SDA/SCL, and registers adapters with `i2c_bit_add_bus()`. EDID probing calls `riva_probe_i2c_connector()`, which invokes `fb_ddc_read()` on the selected adapter and returns the allocated EDID through `out_edid`. Removal and probe-failure paths call `riva_delete_i2c_busses()` to unregister active adapters.

## Dependencies
The file depends on Linux I2C core, `i2c-algo-bit`, fbdev DDC helper `fb_ddc_read()` from `../edid.h`, PCI device parenting, and VGA MMIO access macros from `riva_hw.h` via `rivafb.h`. It assumes `par->riva.PCIO` points at the correct CRTC I/O window and that indexed registers are unlocked before bus creation.

## Integration Points
The main integration point is EDID acquisition in `fbdev.c`, which tries Open Firmware first and then these I2C connectors when `CONFIG_FB_RIVA_I2C` is enabled. The EDID returned here feeds `fb_parse_edid()`, `fb_edid_to_monspecs()`, and the driver's modelist/default-mode setup. Adapter device parents are set to the PCI device, so the buses appear under the RIVA device in the kernel device model.

## Risks
The low-level GPIO code masks and rewrites VGA registers directly; incorrect `ddc_base` or CRTC routing can affect unrelated display registers. `riva_setup_i2c_bus()` uses `strcpy()` into `adapter.name`, relying on short static names. `riva_probe_i2c_connector()` returns `1` when no EDID is found and `0` on success, which is easy to misread as a normal errno convention. Failed adapter registration clears `chan->par`, so callers must check channel liveness.

## Test/Build Signals
Build signal is successful compilation with `CONFIG_FB_RIVA_I2C`. Runtime signals include debug or warning messages from adapter registration, successful EDID discovery logged by `fbdev.c`, valid modes populated from DDC, and clean adapter removal during driver unbind or probe failure.
