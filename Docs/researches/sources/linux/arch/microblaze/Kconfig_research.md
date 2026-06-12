# Research: sources/linux/arch/microblaze/Kconfig

## Purpose
This Kconfig file defines configuration switches for `sources/linux/arch/microblaze`. It determines which architecture features, defaults, and dependent code paths are visible to the Linux configuration system.

## Important APIs/Data Structures
Configuration symbols: MICROBLAZE, CPU_BIG_ENDIAN, CPU_LITTLE_ENDIAN, ARCH_HAS_ILOG2_U32, ARCH_HAS_ILOG2_U64, GENERIC_HWEIGHT, GENERIC_CALIBRATE_DELAY, GENERIC_CSUM, STACKTRACE_SUPPORT, LOCKDEP_SUPPORT, MMU, CMDLINE_BOOL, and 13 more. Imported Kconfig fragments: arch/microblaze/Kconfig.platform, kernel/Kconfig.hz.

## Control Flow
`menuconfig`/`config` parsing exposes symbols in order, beginning with MICROBLAZE, CPU_BIG_ENDIAN, CPU_LITTLE_ENDIAN, ARCH_HAS_ILOG2_U32, ARCH_HAS_ILOG2_U64, GENERIC_HWEIGHT, GENERIC_CALIBRATE_DELAY, GENERIC_CSUM, and 17 more. Control then fans out into included fragments via arch/microblaze/Kconfig.platform, kernel/Kconfig.hz. The file also uses `choice` blocks to force a constrained selection among related options. The practical control effect is enabling or disabling downstream compilation paths.

## Dependencies
Dependencies are configuration-level: selects, defaults, and sourced fragments control whether later architecture code becomes buildable.

## Integration Points
Integration occurs through `make menuconfig`/`oldconfig` and by feeding symbols into surrounding `#ifdef` and Kbuild expressions.

## Risks
Configuration drift is the main risk: invalid defaults or stale dependency chains can make platform code compile in the wrong combinations or hide required options from users.

## Test/Build Signals
Build visibility is driven by configuration symbols such as MICROBLAZE, CPU_BIG_ENDIAN, CPU_LITTLE_ENDIAN, ARCH_HAS_ILOG2_U32, ARCH_HAS_ILOG2_U64, GENERIC_HWEIGHT, GENERIC_CALIBRATE_DELAY, GENERIC_CSUM, STACKTRACE_SUPPORT, LOCKDEP_SUPPORT, and 15 more. The file has no executable tests; its signal comes from `oldconfig/menuconfig` behavior and from whether dependent objects become visible to Kbuild in the intended configurations.
