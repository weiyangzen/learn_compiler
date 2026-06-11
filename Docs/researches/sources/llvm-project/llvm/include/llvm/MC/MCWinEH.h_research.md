# Research: sources/llvm-project/llvm/include/llvm/MC/MCWinEH.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWinEH.h`
Generic Windows EH model: `Instruction` records opcode/register/offset anchored at a label; `FrameInfo` stores function range, handlers, prolog/epilog instructions, packed metadata, unwind version, chained-parent linkage, and split-function segments; `UnwindEmitter` is the abstract backend. This is shared infrastructure under Win64/ARM unwind emission, and it is strongly order-dependent mutable state.
