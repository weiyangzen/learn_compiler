# Research: sources/gcc/libitm/config/aarch64/target.h

## Purpose
Defines the AArch64 transaction jump-buffer layout and lightweight target helpers required by the generic libitm runtime. It is the C/C++ side of the contract paired with `config/aarch64/sjlj.S`.

## Important APIs/Data Structures
The main data structure is `gtm_jmpbuf` containing saved `x29`, `x30`, `x19-x28`, `d8-d15`, and a CFA pointer. It also defines `HW_CACHELINE_SIZE` as `128` and the inline helper `cpu_relax()`.

## Control Flow
There is no substantive control flow; the header provides the data layout and the no-op memory clobber used for spin/wait loops. Runtime code in `beginend.cc` and lock implementations reads `HW_CACHELINE_SIZE` and expects `jb.cfa` to be present.

## Dependencies
Depends on the `GTM HIDDEN` namespace context and on assembly consumers honoring this structure byte-for-byte. The matching AArch64 assembly stub in `sjlj.S` is the critical dependency.

## Integration Points
The `gtm_jmpbuf` layout is consumed by `_ITM_beginTransaction`/`GTM_longjmp` assembly and by generic TLS stack masking logic that refers to `tx->jb.cfa`. Cache-line sizing feeds alignment decisions such as the serial lock placement in `beginend.cc`.

## Risks
The cache-line size is explicitly marked uncertain in a comment, so it is a tuned constant rather than a proven hardware query. Any drift between this structure and the assembly save/restore order would surface as hard-to-debug abort-path corruption.

## Test/Build Signals
Compilation is straightforward; the real signal is successful transactional abort/rollback on AArch64. Unwinding and stack-masking behavior are especially sensitive to the correctness of `cfa` placement.
