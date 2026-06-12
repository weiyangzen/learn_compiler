# Research: sources/linux/drivers/misc/sgi-gru/Makefile

## Purpose
Defines how the SGI GRU driver objects are compiled and enables debug builds to add `-DDEBUG`.

## Important APIs/Data Structures
Uses `ccflags-$(CONFIG_SGI_GRU_DEBUG)` and builds `gru.o` from `grufile.o`, `grumain.o`, `grufault.o`, `grutlbpurge.o`, `gruprocfs.o`, `grukservices.o`, `gruhandles.o`, and `grukdump.o`.

## Control Flow
Kbuild composes the multi-object `gru.o` when `CONFIG_SGI_GRU` is enabled. Debug configuration adds compile-time debug paths.

## Dependencies
Depends on Kbuild and `CONFIG_SGI_GRU`/`CONFIG_SGI_GRU_DEBUG`. Several listed object dependencies are outside this work item and are integration points rather than researched sources here.

## Integration Points
Connects the listed GRU files with additional GRU implementation files that provide tables, procfs, kernel services, main context management, and TLB purge support.

## Risks
The driver is tightly coupled across many objects; omitting any `gru-y` component can break unresolved symbols. Debug flags may alter logging or diagnostic behavior across all compiled objects.

## Test/Build Signals
Build with `CONFIG_SGI_GRU=y` or `m`, and repeat with `CONFIG_SGI_GRU_DEBUG` to verify object composition and debug flag propagation.
