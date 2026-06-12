# Research: sources/linux/drivers/hsi/controllers/Makefile

## Purpose
This Makefile maps the HSI controller Kconfig option to the OMAP SSI controller build artifacts.

## Important APIs/Data Structures
- `omap_ssi-objs` combines `omap_ssi_core.o` and `omap_ssi_port.o` into one composite object.
- `obj-$(CONFIG_OMAP_SSI) += omap_ssi.o` links the composite object when the Kconfig option is enabled.

## Control Flow
- Kbuild evaluates `CONFIG_OMAP_SSI`.
- If enabled, it compiles the core controller and per-port implementation, then links them into `omap_ssi.o`.
- The resulting object is built-in or modular according to the tristate value selected in Kconfig.

## Dependencies
- Depends directly on `CONFIG_OMAP_SSI` from the sibling Kconfig file.
- The object list assumes both source files are required: `omap_ssi_core.c` owns the controller platform driver and `omap_ssi_port.c` owns the exported port platform driver referenced by the core module init.

## Integration Points
- Produces the object that registers both `omap_ssi` and `omap_ssi_port` platform drivers.
- Keeps the port driver in the same module as the controller core, matching the `extern struct platform_driver ssi_port_pdriver` declaration in `omap_ssi.h`.

## Risks
- Splitting the composite object incorrectly would break module init ordering, because the core file registers the port platform driver after the controller platform driver.
- No other controller objects are listed here, so any new HSI controller in this directory needs a separate Kconfig/Makefile entry.

## Test/Build Signals
- A successful `CONFIG_OMAP_SSI` build must produce both `omap_ssi_core.o` and `omap_ssi_port.o`.
- Link errors around `ssi_port_pdriver` or `omap_ssi_port_update_fclk()` indicate the two-object composite relationship has been broken.
