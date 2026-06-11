# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPeephole.cpp

Source group: `group-006514-b3246b3f08e9`
Grouped report: `Docs/researches/groups/group-006514-b3246b3f08e9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPeephole.cpp`

- Purpose: MachineFunction peephole pass for a few local Hexagon-specific cleanups after instruction selection. Implemented optimizations are redundant low-half extraction after `A2_sxtw` or `A4_combineir 0, x`, rewrite of `LSRd_ri ..., 32` plus `COPY :isub_lo` into `COPY :isub_hi`, and elimination of predicate negation by inverting predicated opcodes or swapping mux arms.
- Important symbols/config: pass class `HexagonPeephole`, command-line flags `disable-hexagon-peephole`, `disable-hexagon-pnotp`, `disable-hexagon-optszext`, `disable-hexagon-opt-ext-to-64`. `DisableOptSZExt` and `DisableOptExtTo64` are initialized `true`, so those two transformations are off by default in this code as written; predicate-not folding is on unless disabled.
- Dependencies: uses `HexagonInstrInfo` for `isPredicated` and `getInvertedPredicatedOpcode`, `HexagonRegisterInfo`, `MachineRegisterInfo`, and per-basic-block `DenseMap`s keyed by virtual register numbers. The pass assumes dead code cleanup will run later.
- Integration role: this is a lightweight MIR-level canonicalizer/profitability pass between selection and later cleanup, mainly reducing unnecessary copies/nots and exposing predicated branch/mux forms already supported by the instruction set.
- Risks: transformations are purely intra-basic-block and only track virtual registers, so they intentionally miss cross-block/copy-propagation opportunities. The pass rewrites operands in place and leaves obsolete defining instructions behind for later DCE/DIE; if cleanup does not run, redundant instructions remain. Shared `PeepholeMap` is reused for different idioms, so correctness depends on register-class separation and local use patterns.
- Study notes: the key control flow is a single forward scan per block using `make_early_inc_range`. The most backend-specific logic is the predicate inversion path: generic predicated instructions go through `getInvertedPredicatedOpcode`, while `C2_mux*` are rebuilt manually with swapped operands.
