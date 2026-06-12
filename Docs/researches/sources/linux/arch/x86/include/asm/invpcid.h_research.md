# Research: sources/linux/arch/x86/include/asm/invpcid.h

## Purpose
Wraps the `invpcid` instruction and provides named helpers for the four architectural invalidation scopes.

## Important APIs/Data Structures
- Key data structures: structs `<anonymous>`.
- Important macros/constants: `_ASM_X86_INVPCID`, `INVPCID_TYPE_INDIV_ADDR`, `INVPCID_TYPE_SINGLE_CTXT`, `INVPCID_TYPE_ALL_INCL_GLOBAL`, `INVPCID_TYPE_ALL_NON_GLOBAL`

## Control Flow
Callers choose one of the convenience helpers, which packages the PCID/address descriptor and executes `invpcid` with a memory clobber to prevent reordering past the flush.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 50 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by x86 TLB management code when PCID-aware invalidation is available and finer-grained flush control is desired.

## Risks
TLB invalidation semantics are correctness-critical. Wrong type selection can leave stale translations or over-flush globally shared mappings.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
