# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cipher.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cipher.c`
- Purpose: checks Power8 crypto builtin lowering for AES and polynomial multiply operations.
- Important symbols: `__vcipher`, `__vcipherlast`, `__vncipher`, `__vncipherlast`, `__vpermxor`, `__vpmsumb`, `__vpmsumh`, `__vpmsumw`, `__vpmsumd`.
- Dependencies/config: Power8 on 32/64-bit Linux and AIX; no includes needed because vector syntax is built in.
- Integration role: confirms frontend names map to `llvm.ppc.altivec.crypto.*` intrinsics with correct vector return types and necessary bitcasts for AES ops returning `<2 x i64>`.
- Risks/study notes: the mixed intrinsic signatures are the main ABI detail here; AES helpers bitcast between `<2 x i64>` and `<16 x i8>`, while `vpermxor`/`vpmsum*` are already typed in element lanes.
