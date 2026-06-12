# Research: sources/gcc/libitm/config/s390/target.h

## Purpose
Defines the s390 jump-buffer structure, cache-line sizing, and optional hardware-transaction helpers used by libitm. It ties the generic runtime to s390-specific saved context and HTM detection.

## Important APIs/Data Structures
`gtm_jmpbuf` stores saved general registers, a saved stack pointer in `cfa`, and architecture-dependent floating-point register arrays. The header also defines `HW_CACHELINE_SIZE`, `cpu_relax()`, `TARGET_BEGIN_TRANSACTION_ATTRIBUTE`, and the HTM helper family `htm_available`, `htm_init`, `htm_begin`, `htm_begin_success`, `htm_commit`, `htm_abort`, `htm_abort_should_retry`, and `htm_transaction_active`.

## Control Flow
Compile-time guards decide whether HTM support is available. At runtime, HTM availability is tested via `getauxval(AT_HWCAP) & HWCAP_S390_TE`, and begin/commit/abort helpers wrap the corresponding builtins while temporarily enabling the full machine instruction set through `.machine "all"`.

## Dependencies
Depends on optional `<sys/auxv.h>`, `<htmintrin.h>`, and the layout contract used by `config/s390/sjlj.S`. `beginend.cc` consumes the HTM helper API when `USE_HTM_FASTPATH` is enabled.

## Integration Points
This header integrates s390 transactional-execution support with the generic begin/commit engine and the shared serial lock’s `htm_fastpath` field. The special `TARGET_BEGIN_TRANSACTION_ATTRIBUTE` ensures the transaction-begin function is compiled with soft-float constraints required by the architecture.

## Risks
The split floating-point layout for 31-bit vs 64-bit makes the ABI contract sensitive to mode mismatches. HTM support also depends on both assembler and kernel-reported capability bits, so configuration drift can disable or misroute the fast path.

## Test/Build Signals
Builds with and without HTM-capable toolchains are useful signals. Runtime tests should cover HTM fast-path entry, fallback, and software abort recovery on s390 hardware.
