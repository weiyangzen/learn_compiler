# Research: sources/linux/arch/sparc/prom/cif.S

## Purpose
Implements the low-level PROM Client Interface trampolines for direct calls into IEEE-1275 firmware and callbacks back into kernel code.

## Important APIs/Data Structures
- Entry points: `prom_cif_direct` and `prom_cif_callback`.
- Shares `p1275buf` with `p1275.c` and uses helpers such as `prom_world()` and per-thread register macros.

## Control Flow
- `prom_cif_direct` saves a register window, preserves globals that the PROM handler may clobber, calls the firmware-provided CIF handler, then restores the saved globals.
- `prom_cif_callback` transitions CPU state back into the normal kernel world, invokes the callback function supplied by firmware, and re-enters PROM world before returning the callback result.

## Dependencies
- Depends on `p1275buf`, thread-info offsets, and the PROM world-switch helper.

## Integration Points
- Forms the assembly half of the PROM calling convention used by `p1275_cmd_direct()` and other SPARC64 PROM services.

## Risks
- These trampolines sit on a fragile ABI boundary between firmware and kernel code; register preservation or world-switch mistakes can corrupt arbitrary control flow.

## Test/Build Signals
- Build signal is successful linkage with `p1275.c` and `prom_world()`.
- Runtime signal is reliable PROM calls and callbacks on SPARC64 systems.
