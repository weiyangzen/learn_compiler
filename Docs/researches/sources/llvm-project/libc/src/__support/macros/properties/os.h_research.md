# Research: sources/llvm-project/libc/src/__support/macros/properties/os.h

## Purpose
Detects target operating system families for libc conditional compilation.

## Important APIs/Data Structures
- Defines `LIBC_TARGET_OS_IS_FREEBSD`, `ANDROID`, `LINUX`, `WINDOWS`, and `FUCHSIA` macros as applicable.

## Control Flow
- FreeBSD and Android are detected before Linux; Linux is defined only when `__linux__` is present and FreeBSD/Android were not detected.
- Windows detection accepts `_WIN64` or `_WIN32`; Fuchsia uses `__Fuchsia__`.

## Dependencies
- No includes; depends only on compiler/target predefined OS macros.

## Integration Points
- Consumed by type properties, platform support, and OS-specific libc implementations.
- Provides a central location to add new target OS macros.

## Risks
- Some environments define overlapping OS macros; ordering is part of the behavior.
- Unsupported OS targets fall through with no libc OS macro defined.

## Test/Build Signals
- Cross-compile preprocessor tests should validate each supported OS triple.
- Android-on-Linux detection should confirm only the Android macro is selected where intended.
