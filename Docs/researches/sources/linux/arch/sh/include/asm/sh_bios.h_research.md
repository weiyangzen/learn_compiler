# Research: sources/linux/arch/sh/include/asm/sh_bios.h

## Purpose
Declares the SH BIOS call interface and wrappers used by firmware-assisted boards.

## Important APIs/Data Structures
- Primary callable routines include `sh_bios_console_write`, `sh_bios_gdb_detach`, `sh_bios_get_node_addr`, `sh_bios_shutdown`, `sh_bios_vbr_init`, `sh_bios_vbr_reload`.
- Important macros and constants include `__ASM_SH_BIOS_H`.

## Control Flow
- The file's executable flow is concentrated in `sh_bios_console_write`, `sh_bios_gdb_detach`, `sh_bios_get_node_addr`, `sh_bios_shutdown`, `sh_bios_vbr_init`, `sh_bios_vbr_reload`, which are the main entry points other SH code reaches.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_SH_STANDARD_BIOS`.
- Cross-file linkage is visible through extern declarations like `sh_bios_console_write`, `sh_bios_gdb_detach`, `sh_bios_get_node_addr`, `sh_bios_shutdown`, `sh_bios_vbr_init`, `sh_bios_vbr_reload`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_bios_console_write`, `sh_bios_gdb_detach`, `sh_bios_get_node_addr`, `sh_bios_shutdown`, `sh_bios_vbr_init`, `sh_bios_vbr_reload`.
- File shape signal: this header is 28 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
