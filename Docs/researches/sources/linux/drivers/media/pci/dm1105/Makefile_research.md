# Research: sources/linux/drivers/media/pci/dm1105/Makefile

## Purpose
This Makefile connects the DM1105 driver source to the kernel build system.

## Important APIs/Data Structures
It builds `dm1105.o` when `CONFIG_DVB_DM1105` is enabled and adds `drivers/media/dvb-frontends` to the compiler include path.

## Control Flow
Kbuild conditionally compiles the object based on the config symbol. The include flag makes frontend headers referenced directly by `dm1105.c` resolvable.

## Dependencies
The Makefile depends on the Kconfig symbol and the source tree layout for media frontend headers.

## Integration Points
It is included from the broader media PCI build. Its include path supports headers such as `stv0299.h`, `stv0288.h`, `cx24116.h`, and others used by `dm1105.c`.

## Risks
Changing the include path can break legacy direct frontend includes. The file only builds one object, so any future split would require updates here.

## Test/Build Signals
Successful `CONFIG_DVB_DM1105=m` or built-in compilation confirms the object and include path are correct.
