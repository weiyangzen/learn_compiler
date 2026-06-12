# Research: sources/linux/arch/arm64/include/asm/rwonce.h

## Purpose
This header overrides `READ_ONCE()` semantics for arm64 LTO builds to preserve safe ordering properties when compiler optimization could otherwise weaken address dependencies.

## Important APIs/data structures
Key pieces are the `__LOAD_RCPC` alternative sequence that chooses `ldar*` or `ldapr*`, the qualifier-stripping helper macro `__rwonce_typeof_unqual(x)`, and the architecture-specific `__READ_ONCE(x)` definition compiled only for `CONFIG_LTO`, non-assembler code, and non-vDSO builds.

## Control flow
The custom `__READ_ONCE(x)` switches on object size and emits the corresponding acquire/RCpc load instruction for 1-, 2-, 4-, or 8-byte objects. Larger objects fall back to a volatile C load. The alternative machinery can swap in `ldapr` when the CPU has `ARM64_HAS_LDAPR`. Outside the LTO/non-vDSO case, the file simply falls through to `asm-generic/rwonce.h`.

## Dependencies
It depends on `linux/compiler_types.h`, `asm/alternative-macros.h`, and the generic `rwonce.h`. The comments also show sensitivity to compiler-version behavior.

## Integration points
This affects every arm64 caller of `READ_ONCE()` under the enabled configuration, especially code relying on address-dependency ordering. It is a mitigation for compiler transformations rather than CPU behavior alone, so it sits at the boundary between compiler and architecture memory-model handling.

## Risks
This is subtle memory-ordering code. If the custom load loses acquire semantics or the compiler workaround stops being valid, LTO builds could introduce harmful reorderings that only appear under concurrency. The implementation is intentionally size-specialized; missing a case would silently change semantics for some accesses.

## Test/build signals
Coverage depends on `CONFIG_LTO` builds and CPUs with and without LDAPR support. Runtime signals are indirect: correctness of lockless algorithms and dependency-ordered code under LTO. The `ALTERNATIVE` machinery and fallback to generic `rwonce.h` are the main structural safeguards.
