# Research: sources/gcc/libitm/config/sh/target.h

## Purpose
Defines the SH jump-buffer structure and small target helpers used by generic libitm code and SH assembly stubs. It records the SH-specific preserved register set, including optional FPU state.

## Important APIs/Data Structures
`gtm_jmpbuf` stores saved `r8-r14`, `cfa`, `pc`, `gbr`, and optionally `fpscr` plus `fr12-fr15` when `__SH_FPU_ANY__` is enabled. The header also defines `HW_CACHELINE_SIZE` as `32` and a compiler-barrier `cpu_relax()`.

## Control Flow
There is no runtime branching beyond compile-time inclusion of FPU fields. The type’s `cfa` field is used by generic stack masking and by the SH assembly longjmp restore path.

## Dependencies
Must match `config/sh/sjlj.S` exactly. Generic runtime and lock code also consume `HW_CACHELINE_SIZE` and `cpu_relax()`.

## Integration Points
This header ties SH-specific saved state into libitm’s common transaction lifecycle. The presence of `gbr` reflects SH ABI requirements that are invisible to most other targets.

## Risks
The optional FPU fields make the structure configuration-dependent, so C/assembly mismatch remains the main risk. The cache-line size is also a fixed assumption rather than a detected hardware value.

## Test/Build Signals
Compilation across SH FPU and non-FPU variants is the main build signal. Abort/rollback tests validate the structure against the assembly implementation.
