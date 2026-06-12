# Research: sources/linux/arch/arm64/include/asm/module.lds.h

## Purpose
Extends the arm64 module linker script with placeholder sections for PLTs and ftrace trampolines and with deduplication/placement rules needed for KASAN outlined checks and unwind metadata.

## Important APIs/Data Structures
The exported interface is the `SECTIONS` fragment defining `.plt`, `.init.plt`, `.text.ftrace_trampoline`, `.init.text.ftrace_trampoline`, optional merged `.text.hot`, and optional `.init.eh_frame` placement.

## Control Flow
This is linker-script control flow. It forces the module image to contain architecture-expected sections even when initially empty, merges duplicate `.text.hot` comdat sections under `CONFIG_KASAN_SW_TAGS`, and routes unwind tables into init memory when module-load-time unwinding is all that is needed.

## Dependencies
Depends on linker-script inclusion by the module build, and on KASAN or unwind-table Kconfig options.

## Integration Points
Consumed by the arm64 module build/link pipeline and later by the module loader and ftrace code that expect these sections to exist with stable names.

## Risks
Section-name or placement errors can break module relocation, produce loader warnings, or strand unwind metadata in the wrong lifetime region.

## Test/Build Signals
Signals are clean module links, absence of duplicate `.text.hot` warnings for KASAN-tagged builds, and successful ftrace/module unwind behavior.
