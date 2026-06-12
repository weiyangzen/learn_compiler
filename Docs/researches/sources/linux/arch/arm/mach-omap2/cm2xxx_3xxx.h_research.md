# Research: sources/linux/arch/arm/mach-omap2/cm2xxx_3xxx.h

## Purpose
This header defines CM register offsets and inline MMIO helpers shared between OMAP2 and OMAP3. It is the common register-access layer for older single-block CM implementations.

## Important APIs/Data Structures
Important register-offset macros include `CM_FCLKEN`, `CM_ICLKEN*`, `CM_IDLEST*`, `CM_AUTOIDLE*`, `CM_CLKSEL*`, and `OMAP2_CM_CLKSTCTRL`. The most important APIs are inline helpers such as `omap2_cm_read_mod_reg()`, `omap2_cm_write_mod_reg()`, `omap2_cm_rmw_mod_reg_bits()`, `omap2_cm_read_mod_bits_shift()`, `omap2_cm_set_mod_reg_bits()`, and `omap2_cm_clear_mod_reg_bits()`. Shared field macros like `OMAP_CLKSEL_GFX_MASK` also live here.

## Control Flow
The inline helpers implement a simple read/modify/write access pattern against `cm_base.va + module + idx`. Callers use them heavily in backend logic rather than open-coding MMIO.

## Dependencies
The file includes `cm.h` and `<linux/io.h>`. It depends on `cm_base` being initialized by `cm_common.c`.

## Integration Points
`cm2xxx.c` and `cm3xxx.c` use these helpers as their primary MMIO interface. Any OMAP2/3 caller that wants to touch CM module registers can include this header and operate through the shared abstraction.

## Risks
Because these inlines are low-level and pervasive, mistakes propagate widely. The helpers also assume the caller has handled any necessary locking for RMW operations. Access through `cm_base` means misuse before base initialization will break at runtime rather than compile time.

## Test/Build Signals
Build signals are extensive because most OMAP2/3 CM code depends on this header. Runtime confidence comes from correct register reads and writes across OMAP2 and OMAP3 CM modules.
