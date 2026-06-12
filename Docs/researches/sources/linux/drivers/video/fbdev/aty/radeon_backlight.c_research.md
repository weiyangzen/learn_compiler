# Research: sources/linux/drivers/video/fbdev/aty/radeon_backlight.c

## Purpose

`radeon_backlight.c` implements LCD backlight registration and brightness updates for Radeon fbdev devices. It creates a raw backlight device for LCD panels, translates fbdev backlight curve levels to Radeon LVDS modulation values, and sequences LVDS panel power/backlight bits with required delays.

## Important APIs and Data Structures

- `struct radeon_bl_privdata` stores the owning `radeonfb_info` and whether brightness polarity is inverted for the panel/chip.
- `radeon_bl_get_level_brightness()` maps a fbdev backlight level through `info->bl_curve` into the hardware `0x00..0xff` brightness range and applies inversion when needed.
- `radeon_bl_update_status()` is the `backlight_ops.update_status` callback that updates LVDS/backlight registers.
- `radeon_bl_data` is the `struct backlight_ops` instance passed to `backlight_device_register()`.
- `radeonfb_bl_init()` registers and initializes the backlight device.
- `radeonfb_bl_exit()` unregisters the backlight device and frees private data.

## Control Flow

- Initialization returns immediately unless the primary monitor type is LCD. On PowerMac builds it also requires a compatible `"ati"` or `"mnca"` backlight type.
- `radeonfb_bl_init()` allocates private data, names the device as `radeonbl<node>`, registers a raw backlight device, records the owner pointer, chooses negative brightness polarity by chip family and PowerBook quirks, installs the fbdev default curve, sets maximum brightness and power-on state, and calls `backlight_update_status()`.
- Brightness updates ignore non-LCD outputs. For LCD panels, the function deletes the pending LVDS timer, idles the Radeon engine, reads `LVDS_GEN_CNTL`, then branches on effective brightness.
- For nonzero brightness, the code ensures the panel/display bits are enabled. If LVDS backlight or panel power is currently off, it writes initial enable bits, computes modulation level, records pending LVDS state, and arms `lvds_timer` for the panel power delay. If the panel is already on, it updates modulation level immediately.
- For zero brightness, the code handles a pixel-clock/LVDS ASIC bug by temporarily clearing `PIXCLK_LVDS_ALWAYS_ONb` on mobility/IGP chips, disables modulation and display, delays, clears LVDS on/enable/digital bits in stages, records pending state, arms the timer, and restores the pixel-clock control register.
- Exit checks `info->bl_dev`, unregisters it, frees private data, clears the pointer, and logs unload.

## Dependencies

- Uses Linux backlight core APIs, allocation helpers, timers, jiffies, and microsecond delays.
- Uses Radeon register access helpers and LVDS/PLL bit definitions from the Radeon fbdev environment.
- Depends on `struct radeonfb_info` fields including monitor type, chip family, framebuffer info, LVDS timer, initial/pending LVDS state, panel power delay, mobility/IGP flags, and PowerMac compatibility when enabled.
- Conditional PowerMac paths depend on `CONFIG_PMAC_BACKLIGHT`.

## Integration Points

- Radeon base code calls `radeonfb_bl_init()` after panel detection and `radeonfb_bl_exit()` during teardown when backlight support is compiled.
- The registered backlight device is stored in `rinfo->info->bl_dev`, tying Linux backlight sysfs/control paths to Radeon LVDS register programming.
- The code coordinates with the Radeon LVDS timer by deleting pending work before updates and rearming delayed state transitions through `pending_lvds_gen_cntl`.
- It calls `radeon_engine_idle()` before LVDS writes, integrating panel power changes with acceleration state.

## Risks

- Brightness polarity is selected through chip-family and PowerBook heuristics; unknown panels may be inverted incorrectly.
- LVDS power sequencing is hardware-sensitive. Incorrect delay, bit order, or timer interaction can produce blank panels or unstable backlight behavior.
- The update callback uses `bl_curve` without locking by design because it reads one value; concurrent curve changes would rely on fbdev/backlight core expectations.
- The zero-brightness path changes PLL pixel-clock control temporarily for mobility/IGP chips; failure to restore would affect LVDS timing.
- Initialization failure paths must keep `info->bl_dev` and allocated private data consistent.

## Test and Build Signals

- Build coverage requires Radeon fbdev backlight support and, separately, PowerMac backlight configuration for the platform-gated path.
- Runtime tests should verify sysfs/backlight brightness changes, power-on default brightness, zero-brightness panel-off behavior, restore from zero to nonzero brightness, and teardown/reload.
- Hardware coverage should include at least one inverted-polity chip family and one non-inverted family, plus mobility or IGP hardware for the pixel-clock workaround.
- Suspend/resume and mode-switch tests should watch for LVDS timer races and ensure backlight state remains coherent after acceleration idles or panel power delays.
