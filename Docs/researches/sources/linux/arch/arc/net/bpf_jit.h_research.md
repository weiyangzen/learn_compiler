# Research: sources/linux/arch/arc/net/bpf_jit.h

## Purpose
Declares the interface between the generic BPF JIT core and the ARCv2 backend, including register-management helpers, ALU/load/store emitters, jump validators/generators, and call/return helpers.

## Important APIs/Data Structures
- Defines `ARC_ADDR`, `JIT_REG_TMP`, and the `BUF(b, n)` helper used by emitters to support sizing passes with `buf == NULL`.
- Declares emitter families for moves, loads/stores, ALU ops, shifts, frame setup/teardown, jumps, function calls, byte swaps, and return-value conversion.
- `enum ARC_CC` is the backend's normalized jump-condition vocabulary.

## Control Flow
- This is a declaration-only header; the operational control flow lives in `bpf_jit_arcv2.c`.
- The header establishes the contract that sizing and emission use the same routines, with `BUF()` handling null-buffer advancement safely.

## Dependencies
- Depends on generic BPF headers `<linux/bpf.h>` and `<linux/filter.h>`.
- Assumes ARCv2 backend implementation provides every declared function.

## Integration Points
- Included by `bpf_jit_arcv2.c` and intended for generic `bpf_jit_core.c` consumption.
- The condition-code and emitter contracts define how the architecture backend plugs into the shared JIT pipeline.

## Risks
- Interface drift between this header and `bpf_jit_arcv2.c` would fail compilation or subtly break generic-core integration.
- `BUF()` semantics are critical to keep sizing passes identical to emission passes.

## Test/Build Signals
- Build signal is successful compilation of the generic/core and ARC backend against the same declarations.
- Runtime signal is correct sizing and emission behavior across JIT passes.
