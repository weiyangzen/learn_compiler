# Research: sources/libunwind/src/ppc32/get_func_addr.c

## Purpose
Implements the PPC32 target hook that canonicalizes a symbol value into a callable function address. For PPC32 the hook is intentionally trivial and returns the input unchanged.

## Important APIs/Data Structures
Only API is `tdep_get_func_addr(unw_addr_space_t as, unw_word_t symbol_val_addr, unw_word_t *real_func_addr)`. There are no custom structs; it just participates in the backend target-dependent interface.

## Control Flow
Straight-line success path: copy `symbol_val_addr` to `*real_func_addr` and return `0`. There is no ABI switch, remote memory read, or validation branch.

## Dependencies
Depends only on `unwind_i.h` for PPC32 target types and declarations. Lack of ELF- or accessor-specific headers is a signal that no descriptor decoding is expected.

## Integration Points
Used by higher-level symbol/procedure lookup paths that need an executable entry address. Other PPC32 code can rely on it being side-effect free.

## Risks
Main risk is future ABI mismatch if PPC32 ever gained descriptor-style indirection; the file would silently return the wrong address.

## Test/Build Signals
Very small build surface: one function and one include. Runtime signal is whether PPC32 symbol-based lookups land on the expected entry address.
