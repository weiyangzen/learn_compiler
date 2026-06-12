# Research: sources/linux/net/iucv/Kconfig

## Purpose
Defines configuration entries for S/390 IUCV base support and AF_IUCV socket support.

## Important APIs/Data Structures
- `CONFIG_IUCV` controls the low-level IUCV driver and defaults to built-in on S390.
- `CONFIG_AFIUCV` controls AF_IUCV sockets and defaults to module when `QETH_L3` or `IUCV` is enabled.

## Control Flow
There is no runtime control flow. Kconfig dependency resolution limits both symbols to S390 and presents prompts describing z/VM IUCV and HiperSockets support.

## Dependencies
Both entries depend on `S390`. `AFIUCV` has a default tied to either `QETH_L3` or `IUCV`, reflecting that AF_IUCV can operate over z/VM IUCV or HiperSockets.

## Integration Points
These symbols feed `sources/linux/net/iucv/Makefile`, which builds `iucv.o` for `CONFIG_IUCV` and `af_iucv.o` for `CONFIG_AFIUCV`.

## Risks
The base driver and socket layer can be configured independently enough that AF_IUCV may run with HiperSockets but no low-level IUCV interface. Consumers must handle `pr_iucv == NULL`, as `af_iucv.c` does. Incorrect defaults would affect S390 networking feature availability.

## Test/Build Signals
Build signals are S390 configurations with `CONFIG_IUCV=y/m` and `CONFIG_AFIUCV=m/y`, plus negative coverage on non-S390 where the options should not appear.
