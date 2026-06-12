# Research: sources/llvm-project/lld/test/COFF/Inputs/libcall-archive.s

## Purpose
Assembly fixture defining `___sync_val_compare_and_swap_8`, a helper symbol often needed for 64-bit atomic operations on 32-bit targets.

## Important APIs/Data Structures
Defines global symbol `___sync_val_compare_and_swap_8` as a label with no body beyond the label itself.

## Control Flow
A link that needs the atomic helper can extract this archive member to satisfy the symbol. The empty body keeps focus on symbol availability rather than runtime behavior.

## Dependencies
Depends on COFF assembly, archive symbol indexing, and 32-bit runtime helper naming conventions.

## Integration Points
Used with libcall archive tests to satisfy compiler-emitted helper calls in lld's COFF path.

## Risks
The leading underscores are semantically important for i386 COFF names. Adding code may require architecture-specific instruction validity.

## Test/Build Signals
Test success is archive extraction and resolution of `___sync_val_compare_and_swap_8` without undefined helper diagnostics.

