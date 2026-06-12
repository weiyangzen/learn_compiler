# Research: sources/linux/tools/testing/shared/linux/kconfig.h

## Purpose
Forwards kernel Kconfig helper macros for userspace test compilation.

## Important APIs/Data Structures
Includes `../../../../include/linux/kconfig.h`.

## Control Flow
Consumers use `IS_ENABLED`-style macros backed by the real kernel header and local config defines.

## Dependencies
Depends on available config defines from `autoconf.h` or generated headers.

## Integration Points
Lets shared tests compile kernel code paths controlled by Kconfig macros.

## Risks
If config shims are incomplete, `IS_ENABLED` decisions may not match the intended kernel configuration.

## Test/Build Signals
Successful compilation of config-gated kernel code is the build signal.
