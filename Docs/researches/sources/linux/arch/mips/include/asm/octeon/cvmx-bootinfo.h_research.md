# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-bootinfo.h

## Purpose
This header defines the bootloader-to-application ABI block for Octeon systems. It captures startup memory ranges, clocks, board identity, debugger hooks, compact-flash mappings, device tree location, and core selection state in a versioned structure.

## Important APIs/Data Structures
- Version macros: `CVMX_BOOTINFO_MAJ_VER`, `CVMX_BOOTINFO_MIN_VER`, and `CVMX_BOOTINFO_OCTEON_SERIAL_LEN`.
- `struct cvmx_bootinfo` is the central ABI object, with layout differences for big- vs little-endian builds and conditional fields added across minor versions.
- Config flag macros: `CVMX_BOOTINFO_CFG_FLAG_*`.
- Enumerations: `enum cvmx_board_types_enum` and `enum cvmx_chip_types_enum`.
- Helper functions: `cvmx_board_type_to_string(...)` and `cvmx_chip_type_to_string(...)`.

## Control Flow
Control flow is mostly compile-time. Minor-version gates append fields such as compact-flash mappings, `config_flags`, `fdt_addr`, and `ext_core_mask`. At runtime, consumers read `major_version`/`minor_version` and branch on field availability. The string helpers are simple switch-based decoders over the board/chip enums.

## Dependencies
- Includes `"cvmx-coremask.h"` for `struct cvmx_coremask`.
- Bitfield and field ordering depend on endianness macros.
- The structure is ABI-coupled to bootloader code, so layout compatibility matters more than local readability.

## Integration Points
- Application initialization code reads stack/heap bounds, memory-descriptor pointers, and clocks from `struct cvmx_bootinfo`.
- Board-specific setup uses board type/revision, serial number, MAC base/count, and optional compact-flash or LED base addresses.
- Newer systems use `ext_core_mask` instead of the legacy 32-bit `core_mask`.
- FDT-aware code consumes `fdt_addr` when present.

## Risks
- This is ABI data, so field reordering or size changes are dangerous even if the header still compiles.
- Little-endian layout differs substantially; consumers must not cast or serialize fields assuming big-endian order.
- Older code may incorrectly prefer `core_mask` over `ext_core_mask` on systems with more than 32 cores or OCI numbering.
- `cvmx_board_type_to_string()` returns `NULL` for unlisted values, so callers need a fallback path.

## Test/Build Signals
- Build signal is compatibility with all consumers that include the header.
- Runtime signals are correct boot-time parsing of clocks, memory descriptors, board identity, FDT handoff, and multi-core selection on large-core-count systems.
