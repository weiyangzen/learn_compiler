# Research: sources/linux/scripts/dtc/libfdt/libfdt_internal.h

## Purpose
`libfdt_internal.h` declares private helpers and compile-time checking assumptions shared by libfdt implementation files. It centralizes alignment macros, unchecked pointer accessors, internal loads, sequential-write magic, and safety/performance assumption masks.

## Important APIs/Data Structures
- Alignment macros: `FDT_ALIGN()` and `FDT_TAGALIGN()`.
- Probe/check declarations: `fdt_ro_probe_()`, `fdt_check_node_offset_()`, `fdt_check_prop_offset_()`, `fdt_node_end_offset_()`.
- Internal pointer helpers: `fdt_offset_ptr_()`, `fdt_offset_ptr_w_()`, `fdt_mem_rsv_()`, `fdt_mem_rsv_w_()`.
- Internal endian loads: `fdt32_ld_()` and `fdt64_ld_()`.
- `FDT_SW_MAGIC` marks sequential-write blobs.
- `enum` assumption masks and `can_assume()` control optional validation removal.

## Control Flow
The header's inline functions compute direct pointers into a blob using already-validated header offsets. `FDT_RO_PROBE` wraps `fdt_ro_probe_()` and returns early on error unless `ASSUME_VALID_DTB` is enabled. `can_assume()` returns whether a compile-time mask includes a specific safety assumption.

## Dependencies
- Includes `fdt.h` and expects `libfdt_env.h`/`libfdt.h` context for types and header accessors.
- Tied to all libfdt C files but intentionally not part of the public API.

## Integration Points
- Implementation files use unchecked pointer helpers after public validation to avoid duplicated arithmetic.
- Assumption masks let embedded or size-sensitive builds trade validation code for smaller/faster binaries.
- `FDT_SW_MAGIC` coordinates sequential-write state between `fdt_sw.c` and core probing.

## Risks
- Internal pointer helpers skip bounds checks; callers must validate offsets before use unless assumptions guarantee safety.
- Aggressive `FDT_ASSUME_MASK` settings can turn malformed input into undefined behavior or crashes.
- This header defines implementation policy; external users should not depend on it because it can change with libfdt internals.

## Test/Build Signals
- Build signal: every libfdt implementation file compiles with this header under default and assumption-enabled configurations.
- Safety signal: default builds reject malformed buffers through probe/check paths.
- Size/performance signal: assumption-enabled builds still pass trusted-input tests while compiling out expected checks.
