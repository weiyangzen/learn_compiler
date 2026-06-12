# Research: sources/linux/arch/loongarch/kernel/unwind_guess.c

## Purpose
This file wires the simplest LoongArch unwinder implementation: start from a captured state and advance only through the generic stack-word scanning fallback. It is effectively the minimal unwind backend.

## Important APIs/Data Structures
It exports `unwind_get_return_address()`, `unwind_start()`, and `unwind_next_frame()`. The file relies on the common helpers `__unwind_start()` and `__unwind_get_return_address()` provided by the architecture unwind core.

## Control Flow
`unwind_start()` initializes the state and immediately advances once if the initial PC is not a kernel text address. `unwind_next_frame()` delegates directly to `default_next_frame()`, and `unwind_get_return_address()` just forwards to the common accessor.

## Dependencies
The implementation depends entirely on `<asm/unwind.h>` and the default frame walker in `unwind.c`. Exporting the symbols allows other kernel subsystems to use this backend without knowing the implementation details.

## Integration Points
This backend is one of the selectable unwinder implementations for LoongArch and serves as the fallback path when richer metadata is unavailable. It shares the same public unwind API surface as the ORC and prologue unwinders.

## Risks
Because every frame step is heuristic, traces may be incomplete or wrong on optimized code, interrupt frames, or damaged stacks. The startup adjustment for non-text initial PCs is small but important; if it stops matching entry conventions, first-frame recovery degrades.

## Test/Build Signals
The exported symbols are the main integration contract. Build-time success depends on `default_next_frame()` and the core unwind helpers being present, while runtime signal quality is visible through stack traces on guess-unwinder builds.
