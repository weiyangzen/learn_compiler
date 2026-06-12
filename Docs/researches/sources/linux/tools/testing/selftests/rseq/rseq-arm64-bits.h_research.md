# Research: sources/linux/tools/testing/selftests/rseq/rseq-arm64-bits.h

## Purpose
This header implements AArch64 templated rseq primitive bodies using inline asm-goto.

## Important APIs/Data Structures
It emits `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. The functions use `struct rseq_abi_cs`, `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_STORE_RSEQ_CS`, and AArch64 operation macros from `rseq-arm64.h`.

## Control Flow
Each generated function enters a critical section, validates CPU/MM-CID, performs the requested compare/load/store/copy operation, and commits through a post-commit label. Failure paths return comparison-failure values or call `rseq_bug()` for impossible CPU mismatch states.

## Dependencies
The file depends on template macros, AArch64 register constraints, asm-goto label support, and `rseq_get_abi()` for current ABI fields.

## Integration Points
Included repeatedly by `rseq-arm64.h`, it supplies the primitive layer consumed by the test programs and local `rseq.h` wrappers.

## Risks
Register clobbers and memory constraints must match the assembly bodies. No offset-deref primitive is declared here, so the membarrier offset-deref path is skipped on this architecture in `param_test.c`.

## Test/Build Signals
Build success validates the generated variants. Runtime signals include passing spinlock, increment, list, buffer, and memcpy-buffer tests on AArch64.
