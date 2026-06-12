# Research: sources/linux/tools/thermal/thermometer/Makefile

## Purpose
This Makefile builds the `thermometer` thermal sampling tool against the local thermal tools support library and libconfig.

## Important APIs/Data Structures
Important variables are `srctree`, `CFLAGS`, `LDFLAGS`, `VERSION`, `TARGET=thermometer`, and the pattern compile/link rule.

## Control Flow
`all` builds `$(TARGET)`. The generic `%: %.c` rule compiles `thermometer.c`, defines `VERSION`, and links with `-lthermal_tools` and `-lconfig`. `clean` removes the target.

## Dependencies
The build depends on headers and libraries from `tools/thermal/lib` plus libconfig. It infers `srctree` from the tools directory layout if not supplied.

## Integration Points
This file lets `thermometer.c` use `thermal-tools.h` while reading libconfig configuration files for thermal zone selection.

## Risks
The comment says cgroup tools, which is stale and may confuse maintainers. Like the thermal-engine Makefile, it assigns `CFLAGS` directly and assumes dependent libraries are already built.

## Test/Build Signals
Successful `make` produces the `thermometer` binary. Link failures indicate missing `libthermal_tools` or libconfig.
