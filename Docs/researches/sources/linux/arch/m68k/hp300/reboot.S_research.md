# Research: sources/linux/arch/m68k/hp300/reboot.S

## Purpose
Declares the HP300 reset entry point, but currently implements it as an intentional placeholder that loops indefinitely.

## Important APIs/Data Structures
- Exported symbol: `hp300_reset`.
- The comments describe the intended goal: disable caches/MMU and return to PROM.

## Control Flow
- `hp300_reset` executes `jmp hp300_reset`, creating a self-loop.
- No teardown, MMU/cache disable, or PROM handoff is implemented despite the comment describing that intended design.

## Dependencies
- No includes or external calls.
- The function is referenced from `config.c` through `mach_reset`.

## Integration Points
- Installed as the HP300 machine reset hook by `config_hp300`.
- Any caller expecting an actual reboot will instead hang in this loop.

## Risks
- The file advertises reset support to the platform code but does not provide it.
- Calling `mach_reset` on HP300 currently becomes a deliberate dead end, which is operationally significant.

## Test/Build Signals
- The comment explicitly says it does not work yet, which is the strongest functional signal in the file.
- Build success only proves the symbol exists, not that rebooting works.
