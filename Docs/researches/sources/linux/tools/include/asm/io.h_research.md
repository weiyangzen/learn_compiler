# Research: sources/linux/tools/include/asm/io.h

## Purpose
Dispatches `asm/io.h` to x86-specific or generic MMIO helpers for tools builds.

## Important APIs/data structures
Re-exports whichever `read*`, `write*`, and raw I/O APIs the selected include provides.

## Control flow
Preprocessor selection uses `__i386__` or `__x86_64__` for x86; otherwise it includes `asm-generic/io.h`.

## Dependencies
Depends on `tools/arch/x86/include/asm/io.h` for x86 and `asm-generic/io.h` for other targets.

## Integration points
Included by `linux/io.h`, making it the public tools entry point for I/O accessors.

## Risks
Architecture macro mismatch can select inappropriate accessors. This wrapper adds no compatibility layer beyond include selection.

## Test/build signals
Build representative users on x86 and a generic target; failures are usually missing accessor definitions.
