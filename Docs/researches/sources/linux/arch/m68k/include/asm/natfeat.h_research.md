# Research: sources/linux/arch/m68k/include/asm/natfeat.h

## Purpose
Defines Atari emulator Native Features interface.

## Important APIs/Data Structures
- Call surface: `nf_get_id`, `nf_call`, `nf_init`, `nf_shutdown`, `__printf`
- Constants/macros: `_NATFEAT_H`

## Control Flow
The header first pulls in `linux/compiler.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `nf_get_id`, `nf_call`, `nf_init`, `nf_shutdown`, `__printf`.

## Dependencies
- Direct includes: `linux/compiler.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
