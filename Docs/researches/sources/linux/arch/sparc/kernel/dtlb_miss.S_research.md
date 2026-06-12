# Research: sources/linux/arch/sparc/kernel/dtlb_miss.S

## Purpose
Provides the fast-path data TLB miss handler fragment that is included directly into the SPARC64 trap table. It attempts a TSB lookup and immediate DTLB fill without entering the full software fault path.

## Important APIs/Data Structures
- Reads MMU state through `ASI_DMMU_TSB_8KB_PTR` and `ASI_DMMU`.
- Uses `TSB_LOAD_QUAD()` to fetch a TSB entry and `ASI_DTLB_DATA_IN` to install the translation.
- Relies on external trap-table labels such as `kvmap_dtlb` and `tsb_miss_dtlb`, plus `FAULT_CODE_DTLB`.

## Control Flow
- Load the 8K DTLB TSB base and current tag target.
- Extract context from the tag; if context is zero, branch to `kvmap_dtlb` for kernel mapping handling.
- Otherwise load the TSB entry, compare the tag, and branch to `tsb_miss_dtlb` on mismatch.
- On match, write the translation to `ASI_DTLB_DATA_IN` and `retry` the faulting instruction.

## Dependencies
- Depends on trap-table macros and constants supplied by surrounding assembly includes.
- Assumes the broader trap table provides `kvmap_dtlb` and miss handlers.

## Integration Points
- Executes as part of the low-level DTLB miss trap path before C code.
- Shares conventions with the ITLB miss fragment and the common TSB miss software handlers.

## Risks
- Any mismatch between tag encoding and the expected context/tag layout causes silent wrong fills or spurious software misses.
- Because this runs in the trap table, instruction count and alignment are part of the contract.

## Test/Build Signals
- Build success depends on inclusion into the trap table with the expected macros and labels.
- Runtime health is inferred from stable VM behavior; regressions would show as early boot hangs or frequent fallback misses.
