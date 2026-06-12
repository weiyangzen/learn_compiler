# Research: sources/linux/arch/mips/alchemy/devboards/platform.h

## Purpose
This header exposes the shared DB/PB1xxx platform helper APIs implemented in `platform.c` so individual board files can register PCMCIA sockets and NOR flash consistently.

## Important APIs/Data Structures
- `db1x_register_pcmcia_socket(...)` declares the helper that packages socket resource windows and IRQs into a `db1xxx_pcmcia` platform device.
- `db1x_register_norflash(unsigned long size, int width, int swapped)` declares the helper that registers a `physmap-flash` device with the standard DB/PB partition policy.

## Control Flow
There is no runtime logic in the header. It simply defines the interface contract that board files include and call during their device-setup functions.

## Dependencies
- `<linux/init.h>` for the `__init` annotation.
- The implementation in `platform.c`.

## Integration Points
Included by multiple board-specific C files to avoid duplicating registration signatures and to keep shared helper usage consistent.

## Risks
- The first `db1x_register_pcmcia_socket()` parameter comment says `pcmcia_attr_len` while the implementation treats it as an end address; readers must follow the implementation rather than the parameter name.
- Any prototype drift from `platform.c` would surface as compile-time failures across many board files.

## Test/Build Signals
- Build-time type checking is the main signal here.
- Successful platform-device registration in board setup confirms callers and implementation agree on the interface.
