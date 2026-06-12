# Research: sources/linux/drivers/platform/Kconfig

## Purpose
This top-level Kconfig file aggregates platform-driver submenus under `drivers/platform/`. It does not define options itself; it sources architecture- and vendor-specific Kconfig files.

## Important APIs/Data Structures
The important constructs are `source` directives for subtrees including `mips`, `loongarch`, `goldfish`, `chrome`, `cznic`, `mellanox`, `olpc`, `surface`, `x86`, `arm64`, `raspberrypi`, and `wmi`.

## Control Flow
Kconfig evaluation enters this file from the driver tree and then recursively loads each referenced submenu. Symbols declared in sourced files determine whether corresponding directories are built by `drivers/platform/Makefile`.

## Dependencies
This file depends on the existence and syntactic validity of each referenced `drivers/platform/*/Kconfig` path. It is coupled to `drivers/platform/Makefile`, which uses the symbols defined in those submenus.

## Integration Points
`drivers/platform/chrome/Kconfig` and `drivers/platform/arm64/Kconfig` are directly in this work item and are made visible through this file. Architecture build configurations select or expose those symbols through normal Kconfig dependency resolution.

## Risks
A missing or malformed sourced Kconfig breaks menu parsing globally for platform drivers. Ordering matters for user-visible menu layout but there are no direct symbol defaults here.

## Test/Build Signals
Kconfig parse tests such as `olddefconfig`, `allnoconfig`, and `allyesconfig` exercise this file. Build failures would usually appear as missing sourced files or unresolved symbols in downstream Makefiles.
