# Research: sources/llvm-project/clang/lib/CodeGen/Targets/Lanai.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/Lanai.cpp`
- Purpose: Lanai argument classification driven by a small free-register budget and optional `regparm`.
- Important symbols: `CCState::FreeRegs`, `shouldUseInReg`, `getIndirectResult`, `classifyArgumentType`, `computeInfo`. Aggregates may be packed into an in-reg struct of `i32` elements if they fit remaining registers.
- Dependencies/integration: depends on `FI.getHasRegParm()/getRegParm()`, `getRecordArgABI`, flexible-array detection, and byval realignment decisions against a fixed 4-byte minimum stack alignment.
- Risks/study notes: there is no custom return classifier here; only arguments are specialized. Register exhaustion is stateful and aggressive: if an aggregate does not fit, `FreeRegs` is zeroed, affecting all later args.
