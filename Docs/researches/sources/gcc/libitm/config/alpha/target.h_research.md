# Research: sources/gcc/libitm/config/alpha/target.h

## Purpose
Defines the Alpha jump-buffer structure and target constants used by the generic runtime and Alpha assembly stubs. It is the target-side ABI contract for saved transactional execution state.

## Important APIs/Data Structures
`gtm_jmpbuf` stores the return PC, seven saved integer registers, a CFA pointer, and eight floating-point registers. The header also defines `HW_CACHELINE_SIZE` as `64` and an inline `cpu_relax()` that emits a compiler barrier.

## Control Flow
There is no runtime branching beyond the inline relax helper. The structure is read and written by Alpha-specific assembly and by generic runtime code that assumes `jb.cfa` exists.

## Dependencies
The layout must match `config/alpha/sjlj.S`. Generic stack masking and transaction restart logic depend on the `cfa` field name and placement.

## Integration Points
This header plugs Alpha into the common transaction machinery in `beginend.cc`, TLS stack masking, and the serial-lock alignment logic that consults `HW_CACHELINE_SIZE`.

## Risks
The structure is compact and architecture-specific, so even a small field-order change would break restoration semantics. Since the relax helper is only a compiler barrier, any future Alpha-specific wait tuning would need to happen elsewhere.

## Test/Build Signals
Build success mainly proves that the type compiles consistently with the assembly user. Runtime abort/rollback tests on Alpha are the real correctness signal.
