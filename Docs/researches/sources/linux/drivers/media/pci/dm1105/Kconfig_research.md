# Research: sources/linux/drivers/media/pci/dm1105/Kconfig

## Purpose
This Kconfig entry controls whether the SDMC DM1105 PCI DVB driver is built.

## Important APIs/Data Structures
It defines `CONFIG_DVB_DM1105` as a tristate option named "SDMC DM1105 based PCI cards". It depends on DVB core, PCI, I2C, I2C algorithm bit-banging, I/O port support, and RC core.

## Control Flow
Kconfig selection flow enables the option only when dependencies are met. If media subdriver autoselect is active, it selects tuner/frontend helpers including DVB PLL, STV0299, STV0288, STB6000, CX24116, SI21XX, DS3000, and TS2020.

## Dependencies
The dependency list mirrors what `dm1105.c` uses: DVB framework, PCI resource handling, I2C adapters, GPIO bit-banged I2C, port I/O accessors, and remote-control support.

## Integration Points
The Makefile builds `dm1105.o` when this symbol is enabled. Selected subdrivers satisfy `dvb_attach` paths in `dm1105.c`.

## Risks
If `MEDIA_SUBDRV_AUTOSELECT` is disabled, users must enable compatible frontend/tuner modules manually. `depends on RC_CORE` is separate from media subdriver selection and is mandatory because the driver registers an IR device.

## Test/Build Signals
Menuconfig visibility and successful module build are the primary signals. Runtime depends on the selected frontend modules being available for the actual board.
