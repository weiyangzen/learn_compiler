# Research: sources/linux/arch/x86/include/asm/hugetlb.h

## Purpose
Supplies the x86-specific hugepage capability predicate on top of the generic hugetlb interface.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_HUGETLB_H`, `hugepages_supported`

## Control Flow
No runtime logic beyond the `hugepages_supported()` macro checking `X86_FEATURE_PSE`.

## Dependencies
- Direct includes: `<asm/page.h>`, `<asm-generic/hugetlb.h>`.
- Build signal from the file itself: approximately 10 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Lets generic hugetlb code ask whether x86 hardware supports large pages through the PSE feature.

## Risks
Small surface, but the support predicate feeds feature enablement higher in the stack.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
