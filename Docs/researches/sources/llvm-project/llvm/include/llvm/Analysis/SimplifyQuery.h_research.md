# Research: sources/llvm-project/llvm/include/llvm/Analysis/SimplifyQuery.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/SimplifyQuery.h`
Purpose: packages analysis context for IR simplification routines. Important symbols: `InstrInfoQuery` gates use of instruction-local facts such as metadata, `nuw/nsw`, `exact`, and `nsz`; `CondContext` carries an assumed condition plus affected values; `SimplifyQuery` bundles `DataLayout`, `TargetLibraryInfo`, `DominatorTree`, `AssumptionCache`, `DomConditionCache`, context instruction, undef policy, and ephemeral-use policy, with cheap cloning helpers like `getWithInstruction()` and `getWithoutUndef()`. Integration role: this is a small immutable-ish context object passed through simplifiers rather than recomputing analysis availability per call site. Risk/study note: `UseInstrInfo` and `CanUseUndef` materially change legality, so callers need to select the conservative variant when transforming across instructions or control contexts.
