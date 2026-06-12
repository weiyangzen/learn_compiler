# Research: sources/linux/arch/sparc/kernel/itlb_miss.S

## Purpose
Provides the fast-path instruction TLB miss handler fragment for SPARC64 trap-table inclusion. It performs a TSB lookup and loads the ITLB directly when the translation exists and is executable.

## Important APIs/Data Structures
- Reads `ASI_IMMU_TSB_8KB_PTR` and `ASI_IMMU` to locate the ITLB miss context and TSB base.
- Uses `TSB_LOAD_QUAD()`, `ASI_ITLB_DATA_IN`, and `_PAGE_EXEC_4U`.
- Branch targets include `kvmap_itlb`, `tsb_miss_itlb`, and `tsb_do_fault`, plus `FAULT_CODE_ITLB`.

## Control Flow
- Read the ITLB TSB pointer and current tag target.
- If context is zero, branch to `kvmap_itlb`.
- Otherwise load the candidate TSB entry, compare tags, and branch to `tsb_miss_itlb` on mismatch.
- If the tag matches, verify execute permission via `_PAGE_EXEC_4U`; non-executable entries branch to `tsb_do_fault`, otherwise the handler writes `ASI_ITLB_DATA_IN` and `retry`s.

## Dependencies
- Depends on surrounding trap-table macros/constants and shared TSB miss/fault handlers.

## Integration Points
- Hot-path instruction fault handler before the slower VM fault machinery.
- Mirrors the DTLB miss strategy but adds an execute-permission check.

## Risks
- Execute-bit interpretation must match the page-table format exactly.
- Like all trap-table fragments, this code is layout- and latency-sensitive.

## Test/Build Signals
- Build signal is successful inclusion into the trap table.
- Runtime signals are stable instruction fetch fault handling and lack of early boot execution faults for valid mappings.
