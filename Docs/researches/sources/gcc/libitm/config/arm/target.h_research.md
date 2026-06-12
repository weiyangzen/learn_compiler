# Research: sources/gcc/libitm/config/arm/target.h

## Purpose
Defines the ARM jump-buffer shape and small target helpers that the generic runtime and ARM assembly both rely on. It captures the superset of saved state for optional VFP and iWMMXt preservation.

## Important APIs/Data Structures
`gtm_jmpbuf` contains VFP slots `d8-d15`, iWMMXt slots `cr10-cr15`, preserved core registers `r4-r11`, a CFA pointer, and a saved PC. The header also defines `HW_CACHELINE_SIZE` as `64` and a `cpu_relax()` helper implemented with `__sync_synchronize()`.

## Control Flow
There is no transaction control flow in the header itself. The strongest behavioral choice is that `cpu_relax()` uses a full synchronization barrier instead of a lighter wait hint because of ARM errata and portability concerns noted in comments.

## Dependencies
Must stay layout-compatible with `config/arm/sjlj.S`. Generic stack masking and lock code also depend on `jb.cfa` and `HW_CACHELINE_SIZE`.

## Integration Points
This header is consumed by ARM assembly, generic TLS stack masking, and runtime alignment choices such as serial lock placement. It is part of the begin/abort ABI contract rather than user-facing API.

## Risks
The jump buffer reserves state for optional register files even when not present, so correctness relies on assembly and `GTM_hwcap` coordination rather than on the type alone. The use of a full barrier in `cpu_relax()` may also be conservative enough to affect spin performance.

## Test/Build Signals
Compilation is routine; runtime abort/rollback tests on ARM are the real signal. Performance or contention tests can also reveal whether the heavyweight `cpu_relax()` choice is material.
