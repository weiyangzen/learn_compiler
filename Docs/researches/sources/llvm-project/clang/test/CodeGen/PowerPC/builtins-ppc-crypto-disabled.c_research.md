# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto-disabled.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto-disabled.c`
Purpose: Negative test ensuring crypto builtins are unavailable when `-crypto` is disabled, and that some vector crypto helpers also require `-power8-vector`.

Important symbols/configuration: Includes `<altivec.h>` and calls exposed forms like `__builtin_crypto_vsbox`, `vcipher`, `vncipher`, `vshasigmaw`, `vshasigmad`, plus `vpmsumb`/`vpermxor`. The main check expects “use of unknown builtin” diagnostics. A separate `CHECK-P8V` prefix covers the case where `-power8-vector` is also disabled.

Dependencies: Depends on builtin exposure through `altivec.h`, target feature gating, and diagnostic emission. The test uses both little- and big-endian pwr8 64-bit targets.

Integration role: This is feature-gating coverage for the frontend’s builtin registration layer. It ensures unsupported builtins are not silently accepted or partially lowered when hardware features are absent.

Risks: It checks only unknown-builtin diagnostics, not more specific feature-required errors. Because the code intentionally omits semicolons after vector initializers in LLVM style tests, it is relying on the exact canonical source pattern used in this suite.

Study notes: Distinguish two classes here: AES/SHA builtins need `-mcrypto`; some polynomial/permutation helpers are exposed under the same naming family but additionally depend on `-mpower8-vector`.
