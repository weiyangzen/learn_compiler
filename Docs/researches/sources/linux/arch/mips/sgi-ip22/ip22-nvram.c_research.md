# Research: sources/linux/arch/mips/sgi-ip22/ip22-nvram.c

## Purpose
Implements serial EEPROM/NVRAM access helpers for SGI IP22 firmware data. The implementation is organized around entry points like `eeprom_cmd`, `ip22_eeprom_read`, `ip22_nvram_read`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `eeprom_cmd`, `ip22_eeprom_read`, `ip22_nvram_read`. exported symbols include `ip22_eeprom_read`, `ip22_nvram_read`. notable register or flag macros include `EEPROM_READ`, `EEPROM_WEN`, `EEPROM_WRITE`, `EEPROM_WRALL`, `EEPROM_WDS`.

## Control Flow
The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/export.h`, `asm/sgi/hpc3.h`, `asm/sgi/ip22.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `ip22_eeprom_read`, `ip22_nvram_read`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/export.h`, `asm/sgi/hpc3.h`, `asm/sgi/ip22.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
