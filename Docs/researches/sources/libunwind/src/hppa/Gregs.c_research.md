# Research: sources/libunwind/src/hppa/Gregs.c

## Purpose
Implements HPPA cursor-level access to integer and floating-point registers through DWARF locations.

## Important APIs/Data Structures
Exports `tdep_access_reg()` and `tdep_access_fpreg()`. It works with `struct cursor`, `dwarf_loc`, and HPPA register-number conventions including EH register remapping.

## Control Flow
For integer registers, the function special-cases IP to keep proc-info validity coherent, treats CFA/SP as read-only aliases for `c->dwarf.cfa`, remaps exception-handling pseudo-registers to preserved GPRs, validates the resulting register number, and uses `dwarf_get()`/`dwarf_put()` on the corresponding location. Floating-point access performs the same pattern against `dwarf_getfp()`/`dwarf_putfp()`.

## Dependencies
Depends on `unwind_i.h` and the generic DWARF location access helpers.

## Integration Points
Used by higher-level HPPA APIs like `unw_resume()` and by generic libunwind register access requests routed through the target backend.

## Risks
Pseudo-register remapping and the SP/CFA aliasing are target-specific subtleties that can break exception handling if changed incorrectly.

## Test/Build Signals
Runtime tests should cover reading/writing preserved registers, EH pseudo-registers, IP invalidation of cached proc info, and FP register access.
