# Research: sources/linux/drivers/video/fbdev/carminefb.h

## Purpose
`carminefb.h` defines Carmine framebuffer resource constants, display memory sizing, display-enable bits, and board-specific DRAM initialization values used by `carminefb.c`.

## Important APIs/Data Structures
The header defines PCI BAR indexes (`CARMINE_MEMORY_BAR`, `CARMINE_CONFIG_BAR`), maximum display count, per-display and total framebuffer memory sizes, and bit masks for display 0/display 1 selection. It also defines `CARMINE_DFLT_IP_*` timing/control constants under `CONFIG_FB_CARMINE_DRAM_EVAL` or `CONFIG_CARMINE_DRAM_CUSTOM`.

## Control Flow
There is no runtime control flow. The preprocessor selects one DRAM timing block at build time, and `carminefb.c` uses the resulting macros during hardware initialization.

## Dependencies
The header depends on one of the compile-time board timing macros being defined so the DRAM constants consumed by `carminefb.c` exist.

## Integration Points
`init_hardware()` consumes every `CARMINE_DFLT_IP_*` value to configure clock enable, DRAM mode/timing, refresh, DDR interface, I/O control, and post-reset state. Module parameter `fb_displays` in `carminefb.c` uses the display bit macros.

## Risks
If neither DRAM configuration block is enabled, the C file cannot build because required macros are absent. If the wrong block is selected, hardware initialization may fail or memory access may be unreliable. The fixed `800 * 600 * 4` display memory size matches the largest supported mode in the driver, not arbitrary hardware capability.

## Test/Build Signals
Build validation should exercise the eval and custom DRAM configurations. Runtime signals include whether DRAM initialization completes, whether both display memory offsets are usable, and whether the selected display mask maps to the intended framebuffer devices.
