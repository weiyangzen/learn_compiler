# Research: sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoPropagate.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoPropagate.cpp`
- Purpose: consumer side of IPRA metadata; rewrites call instruction regmask operands using callee-specific saved/clobbered information when available.
- Important symbols: `RegUsageInfoPropagation`, `setRegMask`, `findCalledFunction`, legacy/new-PM pass wrappers, and `RUIP_NAME`.
- Dependencies: `PhysicalRegisterUsageInfo`, `MachineInstr`/`MachineFrameInfo`, module symbol lookup, and regmask operand support in `MachineOperand`.
- Integration role: runs on callers, finds direct callee references, queries previously collected reg-usage masks, and substitutes them into call operands so current-function register allocation can exploit narrower clobber sets.
- Risks: only handles callsites that expose a single direct `Function` via global or symbol operand; indirect calls or unresolved symbols do nothing; propagation is gated on `Function::isDefinitionExact()`, so approximate or interposable callees are ignored.
- Study notes: the pass is intentionally conservative and preserves all analyses; the fast exit on `!hasCalls() && !hasTailCall()` keeps it cheap on leaf functions.
