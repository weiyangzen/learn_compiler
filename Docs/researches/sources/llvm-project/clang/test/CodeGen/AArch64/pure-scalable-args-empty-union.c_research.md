# Research: sources/llvm-project/clang/test/CodeGen/AArch64/pure-scalable-args-empty-union.c

Source group: `group-005112-0d716d295c1b`
Grouped report: `Docs/researches/groups/group-005112-0d716d295c1b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/pure-scalable-args-empty-union.c`
- Purpose: ABI classification test for pure scalable types (PSTs) containing empty unions, contrasting C vs C++ lowering on AArch64 SVE.
- Important symbols/configuration: compiled once as C and once as C++, with `-O3`, `+sve`, and fixed `vscale` bounds. `fvec32` is an SVE vector typedef using `__attribute__((arm_sve_vector_bits(128)))`.
- Important symbols: `S0` contains `fvec32 x[4]` plus `union {} u`; `use0` is declared differently in IR depending on language mode. In C++, `S1` adds `[[no_unique_address]] union {} u`, which changes classification back to register passing.
- Dependencies/integration role: pure ABI contract test. It validates how language rules around empty unions and `[[no_unique_address]]` affect Clang’s AArch64 PCS lowering for scalable-vector aggregates.
- Risks: subtle language-mode sensitivity is the whole point, so this will be fragile to ABI rule changes or frontend reinterpretation of empty-union layout semantics. The test only checks declarations, not full call-site IR details.
- Study notes: the key takeaway is visible in the checks: `S0` passes as four scalable vector registers in C but as `ptr noundef dead_on_return` in C++; adding `[[no_unique_address]]` in C++ restores register passing for `S1`.
