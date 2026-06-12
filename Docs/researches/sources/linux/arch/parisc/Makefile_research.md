# Research: sources/linux/arch/parisc/Makefile

## Purpose
Architecture make logic for PARISC kernel builds. It selects the output image, toolchain emulation mode, CPU tuning flags, function tracing options, cross-compiler fallbacks for compat code, and helper targets such as `bzImage`, `vmlinuz`, `install`, and `palo` integration.

## Important APIs/Data Structures
Key build variables: `boot`, `KBUILD_IMAGE`, `CHECKFLAGS`, `UTS_MACHINE`, `CHECKFLAGS`, `LD_BFD`, `LD_BFD`, `CC_ARCHES_32`. Key targets/rules: `boot`, `KBUILD_IMAGE`, `UTS_MACHINE`, `LD_BFD`, `LD_BFD`, `CROSS32_COMPILE`, `CROSS32CC`, `NOP_COUNT`. Config guards visible in the file: `CONFIG_64BIT`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_MLONGCALLS`, `CONFIG_PA7000`, `CONFIG_PA7200`, `CONFIG_PA7100LC`, `CONFIG_PA7300LC`, `CONFIG_PA8X00`.

## Control Flow
Global kbuild includes this file, then variable assignments branch on `CONFIG_64BIT`, tracing, CPU family, video, and compat options. Target flow runs `all -> bzImage`; `bzImage` and `zImage` are aliases over boot artifacts, while `install` shells out to `palo` when present.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_MLONGCALLS`, `CONFIG_PA7000`, `CONFIG_PA7200`, `CONFIG_PA7100LC`, `CONFIG_PA7300LC`, `CONFIG_PA8X00`. Build-time dependencies come through kbuild variables and inherited toolchain settings, including `boot`, `KBUILD_IMAGE`, `CHECKFLAGS`, `UTS_MACHINE`, `CHECKFLAGS`, `LD_BFD`, `LD_BFD`, `CC_ARCHES_32`.

## Integration Points
Consumed by the top-level kernel build, by `arch/parisc/boot/Makefile`, by the compressed boot image subdir, and by external PARISC boot tooling such as `palo` and the optional `palo.conf` file.

## Risks
Toolchain assumptions are brittle: wrong `LD_BFD`, missing `palo`, or bad `CROSS32_COMPILE` detection breaks image generation. CPU-specific `-march` and cache/call flags can also miscompile older hardware if config and compiler capability drift apart.

## Test/Build Signals
Primary signals are successful `make bzImage`, `make image`, `make install`, and whether generated artifacts land at `arch/parisc/boot/`. Config-sensitive branches show up in the selected compiler flags and compressed image suffix.
