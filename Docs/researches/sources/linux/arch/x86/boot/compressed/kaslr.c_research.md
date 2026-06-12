# Research: sources/linux/arch/x86/boot/compressed/kaslr.c

## Purpose
This file implements physical and virtual address selection for x86 compressed-kernel KASLR. It gathers early entropy, parses boot memory constraints, tracks regions to avoid, scans EFI/e820/KHO memory descriptions, and selects randomized load addresses that can hold the decompressed kernel safely.

## Important APIs/Data Structures
- Public entry point: `choose_random_location(...)`.
- Key helpers: `get_boot_seed()`, `mem_avoid_init()`, `mem_avoid_overlap()`, `process_mem_region()`, `process_efi_entries()`, `process_e820_entries()`, `process_kho_entries()`, `find_random_phys_addr()`, and `find_random_virt_addr()`.
- Important globals: `mem_limit`, `num_immovable_mem`, `mem_avoid[]`, `slot_areas[]`, `slot_area_index`, `slot_max`, and `max_gb_huge_pages`.
- Reuses shared code via `../../lib/kaslr.c`, `../../../../lib/ctype.c`, and `../../../../lib/cmdline.c`.

## Control Flow
- `choose_random_location()` first honors `nokaslr`, sets the KASLR boot flag, initializes `mem_limit`, and records all unsafe regions through `mem_avoid_init()`.
- `mem_avoid_init()` marks the decompressor work area, initrd, command line, boot parameters, `mem=`/`memmap=` exclusions, and immovable ACPI regions.
- Memory scanning then prefers KHO scratch areas, then EFI memory descriptors, then the e820 table.
- Each candidate region is aligned, clipped against limits and avoided ranges, optionally split around 1 GiB huge-page reservations, and recorded as a number of placement slots.
- A random physical slot and, on 64-bit, a random virtual slot are selected using the entropy functions from the shared KASLR library.

## Dependencies
- Depends on `misc.h`, `error.h`, local string helpers, `efi.h`, generated build/version strings, boot parameter definitions, and shared command-line/KASLR helper sources.
- Uses ACPI-derived `immovable_mem` data from `acpi.c`.
- Uses `boot_params_ptr`, EFI descriptors, e820 entries, and optional KHO setup-data structures.

## Integration Points
- Called during decompressor setup to choose where the kernel will decompress and where it will appear virtually.
- Consumes compressed cmdline parsing, EFI helpers, and ACPI immovable-memory discovery.
- Its reasoning about decompressor overlap matches the relocation behavior in `head_32.S` and `head_64.S`.

## Risks
- This file encodes many boot-layout invariants; if the decompressor image layout changes without updating the avoidance logic, boot failures will be subtle.
- It intentionally limits `memmap=` avoidance tracking to four regions; excess entries disable physical KASLR.
- EFI memory selection is conservative by design, avoiding some memory types the spec nominally allows because real firmware has been unsafe in practice.

## Test/Build Signals
- Build signal is inclusion under `CONFIG_RANDOMIZE_BASE`.
- Runtime signals include randomized but valid physical placement, respect for `nokaslr`, `mem=`, `memmap=`, ACPI hotremove topology, and stable behavior across EFI and BIOS boot modes.
