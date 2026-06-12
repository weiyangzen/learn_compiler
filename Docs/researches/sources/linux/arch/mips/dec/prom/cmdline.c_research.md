# Research: sources/linux/arch/mips/dec/prom/cmdline.c

## Purpose
- Builds the kernel command line from DEC PROM-provided argument vectors, accounting for differences between REX and non-REX firmware.

## Important APIs and Data Structures
- `prom_init_cmdline(s32 argc, s32 *argv, u32 magic)` is the only entry point.
- Uses `arcs_cmdline` as the destination buffer and `prom_is_rex(magic)` to choose the starting argument index.

## Control Flow
- Non-REX firmware contributes arguments starting at index 1; REX starts at index 2.
- The function concatenates all remaining arguments separated by spaces.

## Dependencies
- Depends on PROM type detection and the global ARCS command-line buffer.

## Integration Points
- Called from `prom/init.c` after memory setup and machine identification.

## Risks
- Uses `strcat` repeatedly without explicit local bounds checks, relying on the global command-line buffer being large enough for firmware-provided input.

## Test/Build Signals
- Signal is correct propagation of firmware arguments into the final kernel command line on both REX and non-REX systems.
