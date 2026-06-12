# Research: sources/gcc/libitm/config/riscv/target.h

## Purpose
Defines the RISC-V transactional jump-buffer structure and target helpers used by generic libitm code. It is the C/C++ side of the contract matched by the RISC-V assembly stub.

## Important APIs/Data Structures
`gtm_jmpbuf` stores the saved PC, CFA, twelve saved `s` registers, RV32-only padding for alignment, and optional saved FP registers in either `double` or `float` form. The header also defines `HW_CACHELINE_SIZE` as `64` and a `cpu_relax()` helper that uses either the standard `pause` mnemonic or its raw encoding.

## Control Flow
Conditional compilation selects padding and FP field shape based on `__riscv_xlen` and `__riscv_flen`. The relax helper chooses the architectural hint instruction when available, otherwise emits the encoded instruction directly.

## Dependencies
Must remain layout-compatible with `config/riscv/sjlj.S`. Generic runtime stack masking relies on the `cfa` field name, and contention code may use `cpu_relax()`.

## Integration Points
This header connects RISC-V ABI width and optional FP state to the generic transaction engine and lock/spin helpers. It also feeds the assembly jump-buffer offsets indirectly through the shared ABI assumptions.

## Risks
Layout is ABI-dependent and therefore sensitive to mismatched compile flags. The encoded fallback for `pause` is practical but low-level enough that toolchain or ISA-profile changes could make it fragile.

## Test/Build Signals
Cross-builds for RV32/RV64 and F/D floating-point combinations are useful build signals. Runtime abort tests validate the structure/assembly agreement.
