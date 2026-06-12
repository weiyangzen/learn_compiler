# Research: sources/linux/arch/mips/include/asm/sibyte/board.h

## Purpose
This header is the board-selection shim for SiByte platforms. It conditionally includes the correct board-specific header, exposes a generic `swarm_setup()` declaration, and normalizes LED output support for both assembly and C code.

## Important APIs/Data Structures
The two exported interfaces are:
- `void swarm_setup(void);`
- `setleds(...)`, which exists in two forms:
  - An assembler macro that writes four bytes into the board LED window when `LEDS_PHYS` is defined.
  - A C symbol `extern void setleds(char *str);` when LED hardware exists, or a no-op macro when it does not.

The included board headers are selected from `swarm.h`, `sentosa.h`, and `bigsur.h` depending on kernel configuration.

## Control Flow
The header has layered compile-time control flow:
1. Choose the board include based on `CONFIG_SIBYTE_*` symbols.
2. Split on `__ASSEMBLER__` to expose either assembly or C-facing interfaces.
3. Within each branch, check `LEDS_PHYS` to determine whether LED support is real or a stub.

This structure lets very early boot code and normal C code share one board abstraction without introducing runtime dispatch.

## Dependencies
The direct dependencies are board headers:
- `asm/sibyte/swarm.h`
- `asm/sibyte/sentosa.h`
- `asm/sibyte/bigsur.h`

Only one subset is visible per build configuration, so this header is deliberately thin and config-driven.

## Integration Points
Integration happens in two directions:
- Upstream: architecture or board-init code includes `board.h` rather than including every board header directly.
- Downstream: assembly startup code uses the assembler `setleds` macro, while C code calls or stubs `setleds(char *str)` and `swarm_setup()`.

The LED interface depends on the selected board header having defined `LEDS_PHYS`.

## Risks
- The `setleds` interface differs between assembly and C, so callers must use the correct calling convention.
- If no board header defines `LEDS_PHYS`, C callers silently get a no-op macro instead of a link-time failure.
- `swarm_setup()` is named after one board family but exposed as a generic board hook, which can be confusing in multi-board code.

## Test/Build Signals
Useful signals are:
- Successful compile of both assembly and C translation units that include this header.
- Board-specific builds selecting the expected include path and LED behavior.
- No unresolved `setleds` references when LED hardware is absent, because the no-op macro should collapse those call sites.
