# Research: sources/llvm-project/llvm/include/llvm/Support/DebugCounter.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/DebugCounter.h`
- Purpose: infrastructure for selectively enabling/disabling repeated operations to isolate miscompiles or pass bugs.
- Important symbols: singleton `DebugCounter`, nested `CounterInfo`, `shouldExecute`, `parseChunks`, `printChunks`, state save/restore, `activateAllCounters`, `resetAllCounters`, and the `DEBUG_COUNTER` macro.
- Configuration: counters track inclusive interval chunks; empty chunk list means “always execute,” and negative count is documented as always-execute behavior.
- Dependencies: ADT containers, `IntegerInclusiveInterval`, `Debug.h`, `Compiler.h`, `raw_ostream`.
- Integration role: pass developers instrument interesting transformation points and use command-line options to bisect behavior within one pass invocation.
- Risks/study notes: registration currently assumes it happens before CLI parsing; counter state is mutable global singleton state, so tests must reset it to avoid leakage.
