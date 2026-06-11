# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-unions.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-unions.c`
- Purpose: parallel empty-union ABI test for LP64D, again contrasting C and C++ lowering.
- Important symbols/integration: `union u1`, `struct s1`, and expectations that C ignores empty unions while C++ coerces them into integer-sized ABI objects. Study note: small file, but it protects a narrow language-mode-dependent ABI rule.
