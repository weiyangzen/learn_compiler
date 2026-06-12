# Research: sources/linux/arch/alpha/Kbuild

## Purpose
Alpha architecture Kbuild fragment that lists built-in subdirectories and the optional math emulation directory.

## Important APIs/Data Structures
- key variables: obj-y, obj-$(CONFIG_MATHEMU), subdir-

## Control Flow
GNU make evaluates variable assignments first, then activates the relevant targets depending on the requested goal. The interesting flow here is the dependency graph between generated artifacts, phony preparation targets, and recursive descents into subdirectories.

## Dependencies
- The file has minimal direct dependencies beyond the default compiler/toolchain for its language.

## Integration Points
- Contributes Alpha subdirectories to the global Kbuild descent chosen by the top-level build system.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the declared targets generate expected artifacts and whether recursive make goals succeed without stale or missing intermediates.
