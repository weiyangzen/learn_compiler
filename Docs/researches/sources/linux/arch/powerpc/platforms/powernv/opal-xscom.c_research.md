# Research: sources/linux/arch/powerpc/platforms/powernv/opal-xscom.c

## Purpose
`opal-xscom.c` exposes OPAL XSCOM register access through debugfs for firmware/service debugging.

## Important APIs/Data Structures
- `opal_scom_unmangle()`: remaps the indirect-mode nibble so the debugfs offset model can represent XSCOM addresses.
- `opal_scom_read()` / `opal_scom_write()`: firmware-backed 64-bit SCOM transactions.
- `struct scom_debug_entry`: per-chip debugfs context with chip id, DT path blob, and directory name.
- `scom_debug_read()` / `scom_debug_write()`: 8-byte-aligned file operations for bulk register access.

## Control Flow
- `scom_debug_init()` runs at `device_initcall`, requires OPAL firmware, creates `arch_debugfs_dir/scom`, then iterates all nodes with `scom-controller`.
- `scom_debug_init_one()` creates one directory per chip, adds a `devspec` blob with the OF path, and an `access` file for register I/O.
- Reads/writes interpret the file position as a register index shifted by 3 and perform sequential 64-bit XSCOM operations.

## Dependencies
- OPAL XSCOM firmware calls.
- Linux debugfs, OF traversal, and userspace access helpers.

## Integration Points
- Useful for low-level service tooling and diagnostics alongside the PRD and LPC debug interfaces.
- Not part of normal driver function; it is a privileged debug path.

## Risks
- Arbitrary SCOM write access is extremely powerful and can hang or corrupt hardware state.
- Offset and alignment rules are strict; invalid offsets fail with `-EINVAL`.
- The address mangling scheme is debugfs-specific and non-obvious for external tools.

## Test/Build Signals
- `device_initcall(scom_debug_init)` builds it into the generic device-init phase.
- Successful init creates `scom/<chip>/devspec` and `scom/<chip>/access` entries in debugfs.
