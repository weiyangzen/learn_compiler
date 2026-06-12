# Research: sources/linux/arch/hexagon/kernel/setup.c

## Purpose
This file performs high-level Hexagon architecture setup after the earliest assembly boot stage. It calibrates delay loops, records the command line, reserves and discovers memory, parses the device tree, and exposes CPU information through `/proc/cpuinfo`.

## Important APIs/Data Structures
The main interfaces are `calibrate_delay()`, `setup_arch(char **cmdline_p)`, and the `seq_file` helpers `c_start()`, `c_next()`, `c_stop()`, and `show_cpuinfo()`. The boot path consults linker symbols such as `_end`, uses memblock and OF/FDT helpers, and references architecture setup state such as `loops_per_jiffy` and the boot command line.

## Control Flow
`setup_arch()` performs architecture initialization in sequence: it seeds the command line, checks for a boot-info marker near `_end`, initializes architecture memory, parses the flattened device tree, and prepares later subsystems. The `/proc/cpuinfo` support walks a simple CPU iterator through the `seq_file` interface and formats architecture-specific output.

## Dependencies
The file depends on init, delay, memblock, MM, console, OF/FDT, and section headers plus `asm/setup.h` and `asm/processor.h`. It assumes the earliest page tables and execution environment are already established by `head.S`.

## Integration Points
This file is the C-side continuation of boot after `head.S`, and it connects directly to `mm/init.c` for architecture memory setup. Its CPU info view is a user-visible integration point, while OF/FDT parsing drives later device and timer initialization such as `time.c`.

## Risks
Boot parameter parsing and memory discovery bugs can poison the rest of initialization without failing immediately. The marker read near `_end` is also fragile because it assumes a specific bootloader or image layout convention.

## Test/Build Signals
Compile coverage is unconditional. Runtime signals include reaching the normal kernel init path, correct `/proc/cpuinfo` output, proper command-line handling, and sane memblock/device-tree setup during boot logs.
