# Research: sources/linux/drivers/media/dvb-frontends/lnbh25.h

## Purpose
This header exposes the configuration and attach API for the ST LNBH25 LNB supply/control IC.

## Important APIs and Data Structures
Macros define DATA2 feature bits for 22 kHz tone enable, low-power mode, and external tone input mode. `struct lnbh25_config` carries the I2C address and DATA2 configuration byte. `lnbh25_attach()` attaches the chip to an existing DVB frontend.

## Control Flow
Frontend/board code fills the config and calls attach. If the driver is disabled, the inline stub logs a Kconfig warning and returns `NULL`.

## Dependencies
The header includes Linux I2C and DVB frontend types and is implemented by `lnbh25.c`.

## Integration Points
It is used by satellite frontend stacks that need SEC voltage control separate from the demodulator.

## Risks
DATA2 flags are raw bits; invalid combinations are board- and chip-dependent. The configured address must match the implementation's address-shifting convention.

## Test and Build Signals
Kconfig reachability controls whether the real attach exists. Runtime signal is non-NULL attach and successful frontend voltage operations.
