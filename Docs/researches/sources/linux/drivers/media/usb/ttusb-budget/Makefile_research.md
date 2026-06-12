# Research: sources/linux/drivers/media/usb/ttusb-budget/Makefile

## Purpose
Kbuild rules for the TTUSB budget DVB driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_DVB_TTUSB_BUDGET) += dvb-ttusb-budget.o` builds the single driver object.
- `ccflags-y += -I $(srctree)/drivers/media/dvb-frontends` allows direct inclusion of frontend headers.

## Control Flow
No runtime flow exists. Kbuild uses the object assignment and include path during compilation.

## Dependencies
Depends on `CONFIG_DVB_TTUSB_BUDGET` and the DVB frontend header directory. The source includes frontend-specific headers such as VES1820, CX22700, TDA1004X, STV0299, TDA8083, STV0297, and LNBP21.

## Integration Points
Connects the USB driver leaf directory to the DVB frontend source tree at compile time, and to the media USB build graph through the `obj-*` target.

## Risks
If frontend headers move or include paths are centralized elsewhere, this local `ccflags-y` can become stale. A Kconfig symbol mismatch would omit the driver from builds.

## Test/Build Signals
Subtree builds should compile `dvb-ttusb-budget.o` without frontend include errors and produce `dvb-ttusb-budget.ko` for modular configurations.
