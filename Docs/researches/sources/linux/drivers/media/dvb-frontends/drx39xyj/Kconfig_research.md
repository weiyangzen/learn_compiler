# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/Kconfig

## Purpose

`Kconfig` declares the build option for the Micronas DRX-J demodulator frontend driver. It lets kernel configuration select or modularize support for the DRX39xyJ family.

## Important APIs/Data Structures

The key symbol is `CONFIG_DVB_DRX39XYJ`, declared as a tristate named "Micronas DRX-J demodulator". It depends on `DVB_CORE` and `I2C`, defaults to module when media subdriver autoselection is disabled, and describes the hardware as an ATSC 8VSB and QAM64/256 tuner module.

## Control Flow

The file contributes configuration-time control flow only. If dependencies are met, the symbol can be built in, built as a module, or disabled. The chosen value controls Makefile object inclusion and the active versus stubbed `drx39xxj_attach()` declaration in `drx39xxj.h`.

## Dependencies

The configuration depends directly on DVB core support and I2C support. It also interacts with `MEDIA_SUBDRV_AUTOSELECT` through the default module selection rule.

## Integration Points

The symbol is consumed by the local `Makefile` through `obj-$(CONFIG_DVB_DRX39XYJ)` and by `drx39xxj.h` through `IS_REACHABLE(CONFIG_DVB_DRX39XYJ)`. Board drivers that call `drx39xxj_attach()` rely on this symbol to decide whether real attach code is linkable.

## Risks

Misconfigured dependencies would expose a frontend that cannot compile because it needs DVB and I2C APIs. The help text refers to a tuner module, while the symbol name and surrounding files implement demodulator support; this wording can confuse menu users but does not affect build logic.

## Test/Build Signals

Configuration tests should verify the symbol appears only when `DVB_CORE` and `I2C` are available. Build tests should cover `y`, `m`, and `n` outcomes where possible: enabled builds should include `drx39xyj.o`, and disabled builds should compile callers against the inline `NULL` attach stub.
