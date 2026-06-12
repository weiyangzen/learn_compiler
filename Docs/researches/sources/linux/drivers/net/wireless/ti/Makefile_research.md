# Research: sources/linux/drivers/net/wireless/ti/Makefile

## Purpose
This Makefile routes kernel builds into TI wireless driver subdirectories based on selected Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_WLCORE) += wlcore/`
- `obj-$(CONFIG_WL12XX) += wl12xx/`
- `obj-$(CONFIG_WL1251) += wl1251/`
- `obj-$(CONFIG_WL18XX) += wl18xx/`

## Control Flow
Kbuild evaluates each `obj-*` assignment and descends into the matching directory when the symbol is built-in or modular. WL1251 is built when `CONFIG_WL1251` is enabled.

## Dependencies
The file depends on Kbuild and the child directory Makefiles existing at the named paths. Concrete dependency validation is delegated to Kconfig.

## Integration Points
- Paired with `ti/Kconfig` for TI vendor driver discovery.
- Connects the top-level wireless build to `ti/wl1251/Makefile` and the other TI driver families.

## Risks
- Directory names must stay aligned with Kconfig `source` entries and repository layout.
- If a child symbol is selected without a valid child Makefile, the wireless build fails.

## Test/Build Signals
- `make drivers/net/wireless/ti/` with relevant configs should descend into enabled directories.
- Modular WL1251 builds should produce the child objects declared in `ti/wl1251/Makefile`.
