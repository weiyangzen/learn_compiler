# Research: sources/linux/arch/x86/boot/compressed/string.c

## Purpose
Supplies decompressor-local memory routines that avoid compiler builtins or generic kernel implementations the minimal execution environment cannot trust. The file focuses on predictable memcpy/memmove/memset behavior before the normal runtime is established.

## Important APIs/Data Structures
- `____memcpy` uses inline `rep movs*` sequences specialized for 32-bit or 64-bit builds.
- `memset` provides a straightforward byte loop with no dependency on external runtime state.
- `memmove` detects overlap and copies backwards when required.
- `memcpy` warns about overlapping ranges and falls back to `memmove` rather than assuming undefined behavior.

## Control Flow
The file first imports the generic boot string helpers from `../string.c`, then overrides just the raw memory primitives used heavily during decompression. Callers hit `memcpy`, which either takes the fast `rep movs` path or reroutes to `memmove` on overlap, while `memmove` chooses forward or reverse copying based on the source and destination relationship.

## Dependencies
Depends on `error.h` for the overlap warning path and on the shared boot string implementation for non-memory helpers. KASAN aliases are exported conditionally so sanitizers can still bind the expected symbol names.

## Integration Points
Used throughout the compressed boot stub, especially by decompression, ELF copying, relocation, and low-level buffer movement code. It replaces generic kernel memory helpers that may emit unsuitable instructions in this environment.

## Risks
Performance is intentionally simple and correctness-focused; large overlapping copies will be slower than optimized runtime versions. The warning in `memcpy` is diagnostic only, so callers that repeatedly rely on overlap still proceed rather than failing fast.

## Test/Build Signals
Build signal is successful override of the memory symbols without linker conflicts. Runtime signal is stable decompression and relocation behavior without unexpected FPU or advanced-instruction use.
