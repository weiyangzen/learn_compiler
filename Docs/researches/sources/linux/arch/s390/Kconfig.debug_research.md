# Research: sources/linux/arch/s390/Kconfig.debug

## Purpose
This file contains s390-specific debugging options layered on top of `DEBUG_KERNEL`.

## Important APIs/Data Structures
The relevant symbols are `EARLY_PRINTK`, `DEBUG_ENTRY`, `STRICT_MM_TYPECHECKS`, and `CIO_INJECT`.

## Control Flow
The file is purely declarative. `EARLY_PRINTK` defaults on. Other options expose low-level entry-code sanity checks, stricter MM type checking, and a debugfs-based channel-I/O injection facility when prerequisite debug options are enabled.

## Dependencies
It depends on generic debugging symbols such as `DEBUG_KERNEL` and `DEBUG_FS`.

## Integration Points
These symbols influence low-level entry code, MM typing, and CIO debugging elsewhere in the s390 tree. They also feed into build-time configuration that may affect performance-sensitive code generation.

## Risks
The documented risk is performance overhead and debug-only behavior changes. `STRICT_MM_TYPECHECKS` can also change generated code quality, and `CIO_INJECT` creates explicit debugging interfaces not meant for production use.

## Test/Build Signals
The main signals are Kconfig visibility under debug builds and the resulting extra debugfs interfaces or low-level checks at runtime.
