# Research: sources/linux/drivers/media/pci/smipcie/Kconfig

## Purpose
This Kconfig entry exposes the SMI PCIe DVBSky card driver as `CONFIG_DVB_SMIPCIE` and declares the kernel subsystems and media subdrivers needed to build and use it.

## Important APIs/data structures
- `config DVB_SMIPCIE` is a tristate option named "SMI PCIe DVBSky cards".
- Hard dependencies are `DVB_CORE`, `PCI`, `I2C`, and `RC_CORE`.
- `I2C_ALGOBIT` is selected because the driver bit-bangs two I2C buses.
- Optional autoselected media components include `DVB_M88DS3103`, `DVB_SI2168`, `DVB_TS2020`, `MEDIA_TUNER_M88RS6000T`, and `MEDIA_TUNER_SI2157`.

## Control flow
There is no runtime control flow. At configuration time, enabling this symbol allows the Makefile to build `smipcie.o`. With `MEDIA_SUBDRV_AUTOSELECT`, it also pulls in frontend and tuner drivers used by the board-specific attach paths in `smipcie-main.c`.

## Dependencies
The entry depends on core DVB, PCI, I2C, and RC input infrastructure. It coordinates with `sources/linux/drivers/media/pci/smipcie/Makefile` through `obj-$(CONFIG_DVB_SMIPCIE)`.

## Integration points
The help text lists DVBSky S950 V3, S952 V3, and T9580 V3. The C file also contains a TechnoTrend S2-4200 Twin PCI ID; this Kconfig help text does not mention it.

## Risks
Because `RC_CORE` is a hard dependency, the driver cannot be built without remote-control support even for users who only need DVB. Missing autoselected frontend/tuner modules when `MEDIA_SUBDRV_AUTOSELECT` is disabled will lead to attach failures at runtime unless users manually enable them.

## Test/build signals
Build signals are `CONFIG_DVB_SMIPCIE=m/y` causing `smipcie.o` to compile. Configuration tests should verify selected dependencies and that all tuner/frontend modules needed by enabled boards are available. Runtime failure to bind demod/tuner clients often indicates missing optional subdrivers rather than PCI probe failure.
