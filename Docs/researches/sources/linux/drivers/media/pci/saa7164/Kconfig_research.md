# Research: sources/linux/drivers/media/pci/saa7164/Kconfig

## Purpose

This Kconfig file defines the build option for the NXP SAA7164 PCIe bridge driver. It declares the driver as a tristate media option and selects firmware loading, tuner, EEPROM, I2C bit-banging, and likely frontend/tuner subdrivers when media subdriver autoselection is enabled.

## Important APIs and data structures

- `config VIDEO_SAA7164` is the single option controlling the `saa7164` module.
- Dependencies: `DVB_CORE`, `VIDEO_DEV`, `PCI`, and `I2C`.
- Selected support: `I2C_ALGOBIT`, `FW_LOADER`, `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and conditional DVB/frontend tuner drivers.

## Control flow

When `VIDEO_SAA7164` is enabled, the local Makefile builds the composite `saa7164.o` object from several source files. If selected as a module, the resulting module is named `saa7164`; if built in, it is linked into the kernel. The `select` lines ensure the bridge can load firmware and expose virtual I2C/tuner/DVB functionality.

## Dependencies

The driver requires PCIe hardware access, I2C infrastructure, V4L2 video device support, and DVB core support. It also depends on firmware loader support because SAA7164 operation is firmware-mediated. Conditional autoselection covers TDA10048, S5H1411, and TDA18271 subdrivers for supported Hauppauge boards.

## Integration points

This option feeds the sibling Makefile through `CONFIG_VIDEO_SAA7164`. It also connects to broader media configuration for firmware loading, tuner EEPROM parsing, virtual I2C buses, analog video, and DVB demod/tuner subdrivers.

## Risks

- Firmware loading is mandatory for practical device operation, so disabling `FW_LOADER` is not viable.
- Users who disable `MEDIA_SUBDRV_AUTOSELECT` must manually enable the needed frontend/tuner modules for their board.
- Requiring both DVB and V4L2 means minimal analog-only or digital-only configurations may not expose this option.

## Test/build signals

Build signals include visibility of `VIDEO_SAA7164`, successful module build as `saa7164`, selected firmware loader and I2C algorithm support, and no missing frontend/tuner symbols when autoselection is active. Runtime signals include module load, firmware request success, PCI probe, virtual I2C bus creation, and board-specific frontend registration.
