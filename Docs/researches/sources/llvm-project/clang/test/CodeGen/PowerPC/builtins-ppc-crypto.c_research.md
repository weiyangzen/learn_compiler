# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto.c`
Purpose: Positive CodeGen coverage for Power8 crypto/vector builtins and their `altivec.h` wrapper APIs.

Important symbols/configuration: Tests direct builtins like `__builtin_altivec_crypto_vpmsumb/h/w/d`, `vsbox`, `vpermxor`, `vcipher`, `vcipherlast`, `vncipher`, `vncipherlast`, `vshasigmaw`, `vshasigmad`; generic exposed names like `__builtin_crypto_*`; and overloaded wrapper macros/functions such as `vec_permxor`, `vec_sbox_be`, `vec_cipher_be`, `vec_pmsum_be`, `vec_shasigma_be`. Feature set is explicit: `+crypto +power8-vector +isa-v207-instructions`.

Dependencies: Requires `<altivec.h>` overload machinery, builtin dispatch by vector element type, and PowerPC crypto intrinsic lowering to `@llvm.ppc.altivec.crypto.*`.

Integration role: This file validates the whole user-facing surface from header wrappers down to LLVM intrinsics. It checks that overloaded APIs choose the right intrinsic based on vector element width and that BE-specific entry points use distinct `.be` intrinsics where required.

Risks: Some `_e` tests intentionally call `__builtin_crypto_vpmsumb` with wider element types and rely on overload resolution to select `vpmsumh/w/d`; that is subtle and brittle if header overloading changes. The test checks intrinsic names, not lane semantics or endian data interpretation.

Study notes: This is a good map of the crypto builtin API layers. Separate the raw `__builtin_altivec_*` namespace from the higher-level `__builtin_crypto_*` and `vec_*` wrappers; the file proves they converge to the same IR endpoints.
