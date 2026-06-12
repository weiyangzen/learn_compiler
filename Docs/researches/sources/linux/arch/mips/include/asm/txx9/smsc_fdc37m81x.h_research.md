# Research: sources/linux/arch/mips/include/asm/txx9/smsc_fdc37m81x.h

## Purpose
Defines the register map and configuration helpers for the SMSC FDC37M81x Super-I/O chip used on some TXx9 boards. It abstracts the enter/exit-config protocol and logical-device register numbers.

## Important APIs/Data Structures
Callable surface: `smsc_fdc37m81x_init`, `smsc_fdc37m81x_config_beg`, `smsc_fdc37m81x_config_end`, `smsc_fdc37m81x_config_get`, `smsc_fdc37m81x_config_set`. Prominent macros/constants: `_SMSC_FDC37M81X_H_`, `SMSC_FDC37M81X_CONFIG_INDEX`, `SMSC_FDC37M81X_CONFIG_DATA`, `SMSC_FDC37M81X_CONF`, `SMSC_FDC37M81X_INDEX`, `SMSC_FDC37M81X_DNUM`, `SMSC_FDC37M81X_DID`, `SMSC_FDC37M81X_DREV`, `SMSC_FDC37M81X_PCNT`, `SMSC_FDC37M81X_PMGT`, `SMSC_FDC37M81X_OSC`, `SMSC_FDC37M81X_CONFPA0`.

## Control Flow
The header’s runtime surface is the small set of config access helpers, while the many register constants steer board code through the chip’s configuration state machine.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by board bring-up code to configure legacy peripherals such as floppy, serial, or parallel devices behind the Super-I/O block.

## Risks
Super-I/O programming is stateful and easy to brick temporarily; incorrect register selection can disable board peripherals or conflict with firmware setup.

## Test/Build Signals
Build behavior depends on `CONFIG_INDEX`, `CONFIG_DATA`, `CONFIG_ENTER`, `CONFIG_EXIT`. Extern or inline entry points exposed here include `smsc_fdc37m81x_init`, `smsc_fdc37m81x_config_beg`, `smsc_fdc37m81x_config_end`, `smsc_fdc37m81x_config_get`, `smsc_fdc37m81x_config_set`.
