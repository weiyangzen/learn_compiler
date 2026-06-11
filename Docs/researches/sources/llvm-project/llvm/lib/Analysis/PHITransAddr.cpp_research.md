# Research: sources/llvm-project/llvm/lib/Analysis/PHITransAddr.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/PHITransAddr.cpp`
- Purpose: implements `PHITransAddr`, which rewrites address-like expressions across CFG edges through PHI translation, optionally inserting equivalent instructions.
- Important symbols/config: hidden flag `-gvn-add-phi-translation`; helper `canPHITrans`; validation via `verifySubExpr`/`verify`; translation core `translateSubExpr`, `translateValue`, `translateWithInsertion`, `insertTranslatedSubExpr`.
- Dependencies: instruction simplification/value tracking, dominator tree, constants/instructions, command-line support, debug/error streams.
- Integration role: supports analyses/transforms such as GVN by expressing an address in predecessor context. It handles PHIs, casts, GEPs, and optionally `add` with constant RHS; it also consults `DT`, `DL`, `TLI`, and `AC` for simplification and dominance checks.
- Risks/study notes: supported expression grammar is deliberately narrow; unsupported instructions fail translation. State management around `InstInputs` is subtle and correctness-critical. Insertion mode can synthesize instruction chains in predecessors, and the file explicitly questions the cost tradeoff for add translation.
