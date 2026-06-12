# Research: sources/linux/Kconfig

## Purpose
Top-level Kconfig entrypoint that composes the kernel configuration menu tree by sourcing subsystem Kconfig files.

## Important APIs/Data Structures
- sourced Kconfig fragments: scripts/Kconfig.include, init/Kconfig, kernel/Kconfig.freezer, fs/Kconfig.binfmt, mm/Kconfig, net/Kconfig, drivers/Kconfig, fs/Kconfig, security/Kconfig, crypto/Kconfig, lib/Kconfig, lib/Kconfig.debug

## Control Flow
Kconfig processes the file declaratively: sourced fragments are pulled in first, then symbol defaults, dependencies, and `select` relations shape which menu entries and generated configuration symbols become available.

## Dependencies
- sourced fragments: scripts/Kconfig.include, init/Kconfig, kernel/Kconfig.freezer, fs/Kconfig.binfmt, mm/Kconfig, net/Kconfig, drivers/Kconfig, fs/Kconfig, security/Kconfig, crypto/Kconfig, lib/Kconfig, lib/Kconfig.debug
- system/library features touched directly: nm

## Integration Points
- Acts only by sourcing subsystem Kconfig files, so its integration value is in menu composition rather than standalone symbols.

## Risks
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the expected menu entries, defaults, and generated config symbols appear during `make *config` workflows.
