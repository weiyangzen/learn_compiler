# Research: sources/linux/drivers/media/usb/ttusb-budget/Kconfig

## Purpose
Kconfig entry for Technotrend/Hauppauge Nova-USB budget DVB adapters.

## Important APIs/Data Structures
- `config DVB_TTUSB_BUDGET` controls the budget TTUSB driver.
- It is `tristate` and conditionally selects several DVB frontend/tuner helpers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.

## Control Flow
There is no runtime flow. Kernel configuration exposes the option when DVB core, USB, I2C, and PCI support are available; Kbuild then uses the symbol to compile `dvb-ttusb-budget.o`.

## Dependencies
Depends on `DVB_CORE`, `USB`, `I2C`, and `PCI`. Selects frontend support for CX22700, TDA1004X, VES1820, TDA8083, STV0299, STV0297, and LNBP21 when autoselection is active.

## Integration Points
Feeds `CONFIG_DVB_TTUSB_BUDGET` to the Makefile and ensures the demodulator/tuner modules used by `dvb-ttusb-budget.c` are available in typical configurations.

## Risks
The implementation includes many frontend headers and attach paths; missing selects can produce link or runtime attach failures. The `PCI` dependency is inherited from DVB adapter infrastructure even though the hardware transport is USB, which may be surprising if the entry is moved.

## Test/Build Signals
`CONFIG_DVB_TTUSB_BUDGET=m` should build the module and all selected frontend dependencies under autoselect. Build failures around `*_attach` or config structs point to Kconfig dependency drift.
