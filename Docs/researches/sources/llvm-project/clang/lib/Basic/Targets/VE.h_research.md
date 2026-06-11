# Research: sources/llvm-project/clang/lib/Basic/Targets/VE.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/VE.h`
- Purpose: Declares VE target properties, register names/aliases, calling convention acceptance, and asm constraint handling.
- Important symbols/configuration: Constructor sets 64-bit scalar model with 128-bit long double, `RegParmMax = 8`, unaligned access, and `VoidPtrBuiltinVaList`; `getGCCRegNames()` lists `sx0`-`sx63`; aliases map shorter ABI names like `sp`, `fp`, `lr`, `tp`; only asm constraint `'v'` is accepted.
- Dependencies/integration: Supplies frontend target metadata consumed by semantic checking, asm parsing, and builtin lowering.
- Risks/study notes: `NoAsmVariants = true` and minimal constraint support mean inline asm behavior is intentionally narrow; `allowsLargerPreferedTypeAlignment() == false` can matter for aggregate layout portability.
