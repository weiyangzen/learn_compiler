# Research: sources/linux/include/linux/swapfile.h

## Purpose
This header exposes swapfile size limits and migration-entry capability flags shared between generic swapfile code and architecture-specific code.

## Important APIs/Data Structures
The API includes `generic_max_swapfile_size()`, `arch_max_swapfile_size()`, the global `swapfile_maximum_size`, and `swap_migration_ad_supported`.

## Control Flow
Swapfile activation can consult the generic and architecture maximum sizes to reject oversized swap areas. Migration entry code checks `swap_migration_ad_supported` to decide whether accessed/dirty bits can be stored in migration swap entries.

## Dependencies
The header has no direct includes and relies on common kernel type visibility for `unsigned long` and `bool`.

## Integration Points
It is included by `swapops.h` under `CONFIG_SWAP` and by swapfile implementation code that needs arch-specific limits.

## Risks
An incorrect maximum size can allow unencodable swap offsets or unnecessarily limit valid swap files. Incorrect A/D-bit support reporting can lose or misrepresent page-table accessed/dirty state during migration.

## Test/Build Signals
Build signals include architecture implementations providing the declared functions and globals. Runtime signals include swapon boundary tests near the maximum size and migration tests that preserve accessed/dirty behavior when supported.
