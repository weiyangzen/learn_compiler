# Research: sources/gcc/libitm/config/sparc/target.h

## Purpose
Defines the minimal SPARC jump-buffer layout and lightweight target helpers required by generic libitm code. It is the C/C++ side of the SPARC context-save contract.

## Important APIs/Data Structures
`gtm_jmpbuf` contains just `cfa` and `pc`. The header also defines `HW_CACHELINE_SIZE` as `16` and a `cpu_relax()` helper that reads the condition-code register to create a lightweight serialized wait hint.

## Control Flow
There is no meaningful control flow besides the inline relax helper. The reduced jump-buffer structure reflects the SPARC assembly’s reliance on architectural register-window behavior for the rest of the preserved state.

## Dependencies
Must match `config/sparc/sjlj.S`, especially the field ordering used by `JB_CFA` and `JB_PC`. Generic stack masking also depends on the presence of the `cfa` field.

## Integration Points
This header integrates SPARC into the common transaction engine with an intentionally minimal saved-state representation. It also feeds cache-line assumptions used by generic alignment-sensitive code.

## Risks
Because the saved structure is so small, hidden ABI assumptions in the assembly become especially important. The chosen cache-line size is based on documented UltraSPARC T1/T2 characteristics and may not represent all SPARC implementations equally well.

## Test/Build Signals
Compilation is simple; runtime abort/rollback tests on SPARC are the real validation. Performance-sensitive contention tests can also expose whether the cache-line assumption is materially useful.
