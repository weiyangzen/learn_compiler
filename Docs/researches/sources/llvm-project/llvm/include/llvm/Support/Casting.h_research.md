# Research: sources/llvm-project/llvm/include/llvm/Support/Casting.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Casting.h`
LLVM’s core checked-casting framework: `isa`, `cast`, `dyn_cast`, `_if_present` variants, `CastInfo`, `CastIsPossible`, smart-pointer/optional support, and function-object wrappers like `CastTo`/`IsaPred`. Dependencies are `Compiler.h`, LLVM type traits, `optional`, and `<memory>`; it is pervasive infrastructure for LLVM’s RTTI-without-RTTI style. Main risks are template complexity and semantic sharp edges: custom `CastInfo` specializations must implement a coherent set of `isPossible/doCast/castFailed/doCastIfPossible`, and “presence” handling intentionally differs between `dyn_cast` and `dyn_cast_if_present`.
