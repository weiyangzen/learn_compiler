# Research: sources/linux/arch/x86/include/asm/pgtable-invert.h

## Purpose
Implements the PFN inversion rules used for x86 PROT_NONE entries so speculative consumers do not see stale PFNs when an entry crosses between NONE and !NONE states.

## Important APIs/Data Structures
- `__pte_needs_invert()` decides whether a non-zero, non-present entry should have its PFN bits inverted.
- `protnone_mask()` returns either all ones or zero so higher-level code can xor PFNs in and out uniformly.
- `flip_protnone_guard()` handles transitions between inverted and non-inverted states by flipping only the PFN bits covered by the provided mask.

## Control Flow
The control flow is tiny but subtle: consumers call `protnone_mask()` during encode/decode, and `flip_protnone_guard()` only flips PFN bits when the old and new entries disagree about whether inversion should apply.

## Dependencies
- Includes: none.

## Integration Points
- Included by PAE and x86-64 page-table code and referenced indirectly by common helpers in `pgtable.h`.

## Risks
- This logic exists to defend against speculation hazards and stale PFN interpretation; simplifying it incorrectly can reintroduce subtle security or correctness bugs.

## Test/Build Signals
- Validation comes from builds/modes that actually use PROT_NONE inversion: PAE and x86-64 page-table paths.
