# Research: sources/llvm-project/clang/test/CodeGen/arm64_crypto.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64_crypto.c`
Purpose: assembly-level smoke test for AES and SHA2 Neon intrinsics. Important symbols are `test_aese`, `test_aesd`, `test_aesmc`, `test_aesimc`, `test_sha1*`, and `test_sha256*`; configuration requires `+neon +aes +sha2` and checks exact mnemonics such as `aese.16b`, `sha1c.4s`, `sha256h.4s`. Dependency is `arm_neon.h`. Integration role: validates backend instruction selection and operand placement, including `fmov` of scalar SHA state into SIMD lanes. Risk/study note: these tests are sensitive to register-class/operand-order bugs rather than frontend builtin mapping.
