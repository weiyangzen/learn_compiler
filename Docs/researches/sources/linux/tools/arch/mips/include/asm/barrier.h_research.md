# Research: sources/linux/tools/arch/mips/include/asm/barrier.h

## Purpose
This tools header provides MIPS memory barrier macros for Linux tools code. It supplies `mb()`, `wmb()`, and `rmb()` using the MIPS `sync` instruction.

## Important APIs/Data Structures
- `mb()` emits inline assembly that switches to MIPS II mode, executes `sync`, then switches back to MIPS 0 mode.
- `wmb()` and `rmb()` are aliases to `mb()`.

## Control Flow
There is no C runtime control flow. Each macro expands at the call site into a compiler memory clobber plus the `sync` instruction sequence.

## Dependencies
The header is self-contained and expects a MIPS assembler accepting `.set mips2`, `sync`, and `.set mips0`.

## Integration Points
Linux tools code that uses generic barrier names includes this architecture header through tools include paths. It is especially relevant for perf ring-buffer and lock-free data structure synchronization.

## Risks
The file notes it originated from tools/perf and may not fully match kernel `arch/mips/include/asm/barrier.h`. Overly broad full barriers may cost performance, while missing SMP-specific helpers may require generic fallbacks elsewhere.

## Test/Build Signals
Successful MIPS tools builds and assembly acceptance of the `.set` sequence are the key signals. Runtime perf ring-buffer correctness under concurrent producer/consumer use is the behavioral signal.
