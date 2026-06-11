# Research: sources/llvm-project/clang/lib/Basic/Targets/XCore.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/XCore.h`
- Purpose: Declares XCore target ABI/layout choices, register set, EH register mapping, and minimal asm policy.
- Important symbols/configuration: Constructor sets 32-bit-ish alignment model, unsigned-char `wchar_t`, zero-length bitfield alignment behavior, and `VoidPtrBuiltinVaList`; register names are `r0`-`r11`, `cp`, `dp`, `sp`, `lr`; inline asm constraints are rejected.
- Dependencies/integration: Provides target metadata to parsing/semantics/codegen via `TargetInfo`.
- Risks/study notes: `NoAsmVariants = true` plus `validateAsmConstraint=false` makes inline asm essentially unsupported from the frontend’s perspective; `allowsLargerPreferedTypeAlignment() == false` is another layout-relevant knob.
