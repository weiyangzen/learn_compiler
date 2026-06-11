# Research: sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.h

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.h`
- Purpose: public API and core data model for the bit tracker.
- Important symbols/configuration: `BitRef` identifies `(register, bit)`; `RegisterRef` wraps `(Register, subreg)`; `BitValue` defines the lattice (`Top`, `Zero`, `One`, `Ref`) with “bottom” encoded as self-reference; `BitMask` represents bit ranges; `RegisterCell` is the per-register bit vector; `MachineEvaluator` is the target hook point for register-class tracking, subregister masks, non-branch evaluation, and branch evaluation.
- Dependencies: generic LLVM CodeGen types, `SmallVector`, `SetVector`, `DenseSet`, queues, and STL maps/sets. No Hexagon-specific headers appear here.
- Integration role: provides the contract Hexagon-specific passes can use: build a `MachineEvaluator`, run `BitTracker`, query `get`, mutate with `put`/`subst`, or incrementally `visit` modified instructions.
- Risks: the lattice semantics are non-obvious, especially the overloaded use of `Reg == 0` for anonymous/self-like refs. `MachineEvaluator::mask` and `composeWithSubRegIndex` are only partially implemented by default, so subregister-aware users must override them. The API assumes whole-register defs in several places (`putCell`, `visitNonBranch`).
- Study notes: the comments are unusually important; they define the correctness model. `BitValue::meet`, `RegisterCell::self/top/ref`, and the virtual `MachineEvaluator` methods are the minimum concepts to internalize before reading the `.cpp`.
