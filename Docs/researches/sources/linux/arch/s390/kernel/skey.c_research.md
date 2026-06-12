# Research: sources/linux/arch/s390/kernel/skey.c

## Purpose
- Initializes storage keys for linker-collected memory regions that must be accessible under the default key before code runs with non-default access keys.

## Important APIs and Data Structures
- `__skey_regions_initialize()`: iterates the linker-defined `__skey_region_start` to `__skey_region_end` table and applies `PAGE_DEFAULT_KEY`.
- `load_real_address()`: uses `lra` to translate a virtual address into a real address before programming its storage key.
- `skey_regions_initialized`: published flag that other code can use to detect when initialization is complete.

## Control Flow
- For each registered `struct skey_region`, the code rounds the start down to a page boundary and walks page-by-page until the region end.
- Each page address is converted to a real address and passed to `page_set_storage_key(real, PAGE_DEFAULT_KEY, 1)`.
- A barrier precedes `WRITE_ONCE(skey_regions_initialized, 1)` so consumers never observe completion before the keys have been written.

## Dependencies
- Relies on linker-script emission of `.skey_region` entries and on s390 storage-key machinery from `<asm/skey.h>`.
- Uses page alignment constants and low-level inline assembly unavailable on non-s390 architectures.

## Integration Points
- Works with the `.skey_region_table` section defined in `vmlinux.lds.S`.
- Supports later code paths that switch access keys and assume these regions are already on the default key.

## Risks
- A bad region table or failed address translation would leave pages with unexpected keys and cause difficult-to-debug protection faults.
- The routine assumes page granularity; malformed region bounds could miss a trailing page or touch more than intended.

## Test/Build Signals
- Correctness is mostly a boot/runtime property: successful execution under non-default keys and absence of storage-key protection faults are the practical signals.
- Build linkage depends on `.skey_region` contributors and the linker script exposing region boundaries.
