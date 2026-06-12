# Research: sources/linux/arch/sparc/lib/GENbzero.S

## Purpose
This file provides generic SPARC64 implementations of `memset`, `bzero`, and `clear_user`, plus a runtime patch routine that redirects generic libc-style entrypoints to these optimized implementations.

## Important APIs/Data Structures
- Functions: `GENmemset`, `GENbzero`, `GENclear_user`, and `generic_patch_bzero`.
- Macro `EX_ST` wraps fault-tolerant stores and emits `__ex_table` fixups to `__retl_o1_asi`.
- Patch helper macro `GEN_DO_PATCH` writes branch-and-nop sequences into legacy entrypoints like `memset`, `__bzero`, and `__clear_user`.

## Control Flow
- `GENmemset` expands a byte pattern to a full 64-bit fill value and falls into `GENbzero` logic.
- `GENbzero` selects tiny, medium, or large loops based on length and alignment, using byte stores for unaligned/tiny tails and 64-byte unrolled loops for bulk zeroing.
- `GENclear_user` reuses the same core loops but preserves or switches to `ASI_AIUS` for user-access semantics.
- Any faulting store returns via exception-table fixup instead of trapping.
- `generic_patch_bzero` rewrites existing symbol entrypoints at runtime to branch into these generic implementations.

## Dependencies
- Depends on SPARC `%asi` handling, exception-table support, and external `__retl_o1_asi` fixup helpers.
- Runtime patching assumes writable text during early patch phase and correct instruction-cache flushing.

## Integration Points
- Used by low-level memory and user-copy code once `generic_patch_bzero` redirects legacy symbols.
- Shares linker/runtime expectations with other patchable SPARC assembly code.

## Risks
- `%asi` save/restore is central; a bad restore corrupts later memory operations.
- Runtime binary patching must compute branch displacements correctly and flush the modified instructions.
- The `clear_user` path intentionally tolerates faults, so error-return conventions matter.

## Test/Build Signals
- Explicit `__ex_table` entries and text-patching logic are strong indicators that both fault paths and runtime patch flow need coverage.
- Exported assembly symbols make link failures immediate if the expected generic entrypoints or helpers disappear.

