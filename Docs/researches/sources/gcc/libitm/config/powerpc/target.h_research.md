# Research: sources/gcc/libitm/config/powerpc/target.h

## Purpose
Defines the PowerPC jump-buffer layout, cache-line sizing, and optional hardware-transaction helpers used by libitm. It connects generic transaction control flow to PowerPC-specific saved context and HTM availability checks.

## Important APIs/Data Structures
`gtm_jmpbuf` includes optional vector state, optional floating-point state, preserved GPRs, CFA, saved PC, TOC, and condition register. The header defines `HW_CACHELINE_SIZE`, `cpu_relax()`, and, when supported, HTM helpers such as `htm_available`, `htm_init`, `htm_begin`, `htm_begin_success`, `htm_commit`, `htm_abort`, `htm_abort_should_retry`, and `htm_transaction_active`.

## Control Flow
Most logic is compile-time selection of ABI and HTM support. At runtime, the HTM helpers query either `__builtin_cpu_supports` or `getauxval(AT_HWCAP2)` and drive retry-oriented fast-path behavior used by `beginend.cc`.

## Dependencies
Depends on optional `<sys/auxv.h>` and `<htmintrin.h>`, compiler CPU builtins, and the PowerPC assembly save/restore layout in `config/powerpc/sjlj.S`. `beginend.cc` consumes the HTM helpers when `USE_HTM_FASTPATH` is defined.

## Integration Points
This header integrates PowerPC hardware transactional memory into the generic runtime and exposes the jump-buffer contract for abort recovery. The `htm_fastpath` field in the lock classes is explicitly designed to cooperate with the helpers defined here.

## Risks
HTM availability detection is environment-sensitive and uses different strategies depending on compiler support. Because the jump buffer conditionally includes vector and FP state, mismatched feature flags between C and assembly remain a major risk.

## Test/Build Signals
Tests should cover both HTM-enabled and HTM-disabled PowerPC environments, plus abort recovery with FP/vector state live. Build signals include successful inclusion of `htmintrin.h` and correct assembly/C structure agreement.
