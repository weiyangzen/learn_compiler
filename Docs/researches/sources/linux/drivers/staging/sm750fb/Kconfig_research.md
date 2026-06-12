# Research: sources/linux/drivers/staging/sm750fb/Kconfig

## Purpose
`Kconfig` defines the build-time configuration symbol for the Silicon Motion SM750 framebuffer staging driver. It controls whether the driver is built, what kernel facilities must be present, and which framebuffer helper libraries are selected.

## Important APIs/Data Structures
- `config FB_SM750` is a tristate option, allowing disabled, built-in, or module builds.
- The prompt is `"Silicon Motion SM750 framebuffer support"`.
- `depends on FB && PCI && HAS_IOPORT` requires framebuffer core, PCI support, and port-I/O availability.
- `select FB_MODE_HELPERS`, `FB_CFB_FILLRECT`, `FB_CFB_COPYAREA`, and `FB_CFB_IMAGEBLIT` pulls in standard framebuffer mode and cfb rendering helpers.
- The help text describes the driver as supporting Silicon Motion SM750 chips with 2D acceleration and dual-head support, and notes the module name `sm750fb`.

## Control Flow
Kconfig has declarative control flow. If the dependencies are met, the user can choose `n`, `m`, or `y`. Choosing `m` or `y` sets `CONFIG_FB_SM750`, which drives the Makefile entry that builds the `sm750fb` object and the listed component objects.

## Dependencies
The option depends on kernel framebuffer infrastructure, PCI bus support, and I/O port support. The selected framebuffer helper symbols become build dependencies for the source files that call cfb and mode helper routines.

## Integration Points
`sources/linux/drivers/staging/sm750fb/Makefile` consumes `CONFIG_FB_SM750` via `obj-$(CONFIG_FB_SM750) += sm750fb.o`. The source files in this subset are included in `sm750fb-objs`, so this Kconfig symbol controls whether `ddk750_chip.c`, `ddk750_power.c`, `ddk750_mode.c`, and `ddk750_display.c` are compiled.

## Risks
- `select` bypasses dependency checks of selected symbols, so selected helper options should remain safe under the declared dependencies.
- The `HAS_IOPORT` dependency is significant because several DDK paths use legacy port I/O for SM750LE VGA mode setup.
- As a staging driver, API churn in framebuffer helpers or PCI setup can break builds even when the Kconfig dependencies are satisfied.

## Test/Build Signals
- Kconfig tests should verify the option is hidden when `FB`, `PCI`, or `HAS_IOPORT` is unavailable.
- Build matrix coverage should include `CONFIG_FB_SM750=m` and `CONFIG_FB_SM750=y`.
- Module builds should produce a module named `sm750fb`.
- Dependency checks should confirm the selected cfb and mode helper objects are available before compiling the driver.
