# Research: sources/linux/tools/testing/selftests/rseq/rseq-arm.h

## Purpose
This ARM header defines architecture-specific rseq signatures, memory barriers, and assembly macros, then emits ARM rseq primitive variants by repeatedly including `rseq-arm-bits.h`.

## Important APIs/Data Structures
Important macros include `RSEQ_SIG`, `rseq_smp_mb/rmb/wmb`, acquire/release helpers, `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_CMP_CPU_ID`, `RSEQ_ASM_DEFINE_ABORT`, and `RSEQ_ASM_DEFINE_CMPFAIL`. It emits CPU-ID, MM-CID, and CPU-ID-independent relaxed/release variants through the template macros.

## Control Flow
The header has compile-time branches for instruction encoding/endian handling and then expands the bits header under different template modes. Runtime control flow is contained in the generated inline assembly.

## Dependencies
It depends on ARM assembler syntax, `__rseq_str` helpers from the common rseq headers, `rseq-bits-template.h`, and `rseq-arm-bits.h`.

## Integration Points
ARM rseq tests include this through `rseq.h`. The generated primitives are used by `basic_percpu_ops_test.c` and `param_test.c`.

## Risks
Abort signature encoding, table placement, and barrier strength are ABI-sensitive. A mismatch between the generated table and critical-section labels can cause kernel restart handling to fail.

## Test/Build Signals
ARM build success verifies macro and assembler compatibility. Runtime signals come from passing rseq registration and primitive stress tests on ARM.
