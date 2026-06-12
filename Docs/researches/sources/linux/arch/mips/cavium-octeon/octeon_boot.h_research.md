# Research: sources/linux/arch/mips/cavium-octeon/octeon_boot.h

## Purpose
- Defines the small subset of Octeon bootloader data structures and constants needed by kernel-side SMP and boot coordination code.
- Avoids importing a larger bootloader header set by duplicating only the fields the architecture code actively consumes.

## Important APIs and Data Structures
- `struct boot_init_vector` describes per-core boot vectors: boot code address, application start hook, global-data register value, boot info address, and flags.
- `struct linux_app_boot_info` mirrors bootloader state relevant to core availability, cache settings, boot entry addresses, and device base addresses, with explicit endianness layout handling.
- Constants such as `LABI_ADDR_IN_BOOTLOADER`, `LABI_SIGNATURE`, `AVAIL_COREMASK_OFFSET_IN_LINUX_APP_BOOT_BLOCK`, `LINUX_APP_BOOT_BLOCK_NAME`, and `BOOTLOADER_BOOT_VECTOR` define where bootloader coordination structures live.

## Control Flow
- The header itself has no executable control flow, but its layouts drive hotplug and secondary-boot code in `smp.c`.
- `smp.c` uses `linux_app_boot_info` and `boot_init_vector` to discover hotplug capability, update available core masks, and program restart vectors for offlined/booted cores.

## Dependencies
- Depends only on Linux fixed-width integer types and compile-time endianness selection via `__BIG_ENDIAN_BITFIELD`.
- Assumes bootloader memory layout and structure packing remain compatible with the kernel's view.

## Integration Points
- Included directly by Octeon SMP code for CPU bring-up and CPU hotplug paths.
- Constants tie kernel code to bootloader-owned physical addresses and named bootmem blocks.

## Risks
- This is an ABI contract with firmware; field drift between bootloader and kernel copies would corrupt core masks or boot vectors.
- The duplicated structure intentionally omits unrelated bootloader fields, so future code changes must verify offsets before extending usage.

## Test/Build Signals
- The strongest signal is successful secondary CPU bring-up and hotplug behavior on platforms whose bootloader exposes `LABI_SIGNATURE`.
- Because the file is a pure header, regressions surface indirectly through SMP boot, CPU offlining, or bootloader handoff failures rather than through standalone build logic.
