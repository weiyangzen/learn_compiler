# Research: sources/linux/tools/testing/selftests/rseq/rseq-riscv.h

## Purpose
This RISC-V header defines rseq signature, fences, register-size-sensitive load/store macros, assembly operation helpers, and template expansion for RISC-V rseq primitives.

## Important APIs/Data Structures
It defines `RSEQ_SIG` as a `csrr mhartid, x0` encoding, `RISCV_FENCE`-based memory barriers, `REG_L`/`REG_S` for 32-bit versus 64-bit, temporary registers, rseq table/abort macros, compare/load/store helpers, and `RSEQ_ASM_OP_R_DEREF_ADDV`.

## Control Flow
Preprocessor logic selects register-size-specific instructions. Template expansions include CPU-ID, MM-CID, and CPU-ID-independent variants by repeatedly including `rseq-riscv-bits.h`.

## Dependencies
It depends on RISC-V assembler syntax, common rseq macros, and the corresponding bits header.

## Integration Points
Selected by `rseq.h` on RISC-V, it supports the per-CPU operation tests and offset-deref membarrier path via the bits header's `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`.

## Risks
The signature intentionally avoids `ebreak` because debuggers may use it; changing it could collide with tooling. Fence semantics and register-size selection must match the target ABI.

## Test/Build Signals
RISC-V builds validate assembler syntax. Runtime signals include successful basic rseq tests plus membarrier mode where supported.
