# Research: sources/linux/arch/mips/include/asm/prefetch.h

## Purpose
This header standardizes MIPS prefetch hint values and provides assembly macros that emit prefetch instructions only when the target CPU configuration claims support.

## Important APIs/Data Structures
It defines hint constants such as `Pref_Load`, `Pref_Store`, `Pref_LoadStreamed`, `Pref_StoreStreamed`, `Pref_LoadRetained`, `Pref_StoreRetained`, `Pref_WriteBackInvalidate`, and `Pref_PrepareForStore`. In assembler builds it also defines macros like `__pref`, `pref_load`, `pref_store`, `pref_load_streamed`, and `pref_wback_inv`.

## Control Flow
There is no runtime branching in C. In assembler, each macro expands to a real `pref` instruction only when `CONFIG_CPU_HAS_PREFETCH` is enabled; otherwise it disappears. That means the control decision is entirely compile-time.

## Dependencies
The header is almost self-contained. Its only meaningful dependency is the `CONFIG_CPU_HAS_PREFETCH` Kconfig symbol used by the assembly macros.

## Integration Points
Assembly routines can include this file to express prefetch intent without hardcoding hint numbers or having to wrap each instruction in local `#ifdef`s. The header comments also document CPU-specific quirks, which explains why higher layers should not assume all architectural hints behave usefully on every implementation.

## Risks
The primary risk is over-trusting the architectural hint names. The comments document multiple CPU families where some hints are no-ops or broken, so performance tuning that assumes uniform prefetch behavior may regress or do nothing on specific MIPS parts.

## Test/Build Signals
Build signals come from successful macro expansion in assembler-only contexts. Runtime validation is performance-oriented rather than functional: correct systems still behave without prefetch, but tuned paths may benefit only on CPUs whose implementations honor the selected hints.
