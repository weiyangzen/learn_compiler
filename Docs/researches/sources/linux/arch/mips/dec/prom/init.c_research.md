# Research: sources/linux/arch/mips/dec/prom/init.c

## Purpose
- Initializes the DEC PROM abstraction layer by selecting callback vectors, registering the early console, validating CPU family choice, and invoking memory, machine, and command-line setup.

## Important APIs and Data Structures
- Global function pointers such as `__rex_bootinit`, `__rex_getbitmap`, `__prom_getchar`, `__prom_getenv`, `__prom_printf`, and the PMAX file-operation hooks represent the firmware API surface.
- `which_prom()` selects either REX or non-REX callback implementations.
- `prom_init()` is the main boot hook.

## Control Flow
- `prom_init()` reads firmware arguments, calls `which_prom()`, optionally clears caches for REX, registers the PROM console, checks that the configured CPU family matches the runtime CPU, then runs `prom_meminit()`, `prom_identify_arch()`, and `prom_init_cmdline()`.
- Mismatched CPU-family builds print a specific message and halt immediately via `dec_machine_halt()`.

## Dependencies
- Depends on firmware argument register conventions, current CPU-type helpers, PROM callback entry-point layouts, and the subordinate PROM support files.

## Integration Points
- Serves as the root of DEC PROM boot setup and establishes the callback pointers consumed elsewhere in the subtree.

## Risks
- Incorrect PROM-vector interpretation would poison every later PROM callback.
- The code halts on CPU-family mismatch rather than attempting fallback behavior, which is appropriate but unforgiving.

## Test/Build Signals
- Signals include early console output, valid PROM callbacks, correct CPU-family gating, and successful handoff to memory/machine identification.
