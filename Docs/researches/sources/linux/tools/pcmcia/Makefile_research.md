# Research: sources/linux/tools/pcmcia/Makefile

## Purpose
Builds the small PCMCIA helper program in this directory.

## Important APIs/Data Structures
- `CC := $(CROSS_COMPILE)gcc` selects the compiler.
- `CFLAGS := -I../../usr/include` adds kernel UAPI include access.
- `PROGS := crc32hash` lists the single tool.
- Targets are `all` and `clean`.

## Control Flow
The default `all` target builds `crc32hash` through make's implicit C build rule. `clean` removes the generated program.

## Dependencies
Depends on GNU make implicit rules, a configured C compiler, and headers under `../../usr/include`.

## Integration Points
Supports the standalone `crc32hash.c` utility, likely used by maintainers or scripts needing PCMCIA-style CRC hashes.

## Risks
Reliance on implicit rules keeps the file short but hides exact compile/link commands. The include path assumes this tool is built from the expected kernel tools layout.

## Test/Build Signals
`make -C tools/pcmcia` should produce `crc32hash`; `make clean` should remove it. Cross builds are controlled by `CROSS_COMPILE`.
