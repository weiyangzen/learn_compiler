# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/Kconfig

## Purpose
Defines the kernel configuration switch for the Sony CXD2880 DVB-T2/T tuner-demodulator frontend driver.

## Important APIs/Data Structures
The only symbol is `CONFIG_DVB_CXD2880`, a tristate option displayed as "Sony CXD2880 DVB-T2/T tuner + demodulator". It depends on `DVB_CORE` and `SPI`, and defaults to module build when `MEDIA_SUBDRV_AUTOSELECT` is disabled.

## Control Flow
Kconfig selection controls whether the CXD2880 object is not built, built into the kernel, or built as a loadable module. The public `cxd2880_attach()` declaration in `cxd2880.h` is also guarded by this symbol through `IS_REACHABLE()`.

## Dependencies
The driver requires DVB core infrastructure and Linux SPI support. The default policy follows media subsystem frontend auto-selection conventions.

## Integration Points
This file is consumed by the parent media frontend Kconfig tree. It gates the `Makefile` object rule and external caller visibility of the real attach path.

## Risks
Missing `SPI` or `DVB_CORE` prevents building the driver. If bridge drivers call `cxd2880_attach()` while the symbol is unreachable, the inline stub returns `NULL`, so probe paths must be robust.

## Test/Build Signals
Useful build checks are `CONFIG_DVB_CXD2880=n`, `m`, and `y` with SPI enabled. Runtime validation starts with module load/probe on an SPI-connected CXD2880 design.
