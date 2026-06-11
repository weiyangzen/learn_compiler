# Research: sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias.cpp`
- Purpose: baseline constructor-alias coverage plus a non-alias case handled via RAUW for an inline constructor.
- Important symbols/config: `B::B()` produces `C1 -> C2` alias in CIR/LLVM/OGCG; `Struk`’s inline ctor does not emit a separate `C1` in CIR and calls `C2` directly.
- Dependencies: `-mconstructor-aliases`, Itanium ctor naming (`C1` complete, `C2` base), and symbol replacement logic.
- Integration role: distinguishes when CIR creates explicit aliases versus when it canonicalizes calls to the emitted constructor definition.
- Risks: symbol-emission-order-sensitive and easy to regress during constructor emission refactors.
- Study notes: `bar` exercises alias call sites; `baz` exercises the RAUW path.
