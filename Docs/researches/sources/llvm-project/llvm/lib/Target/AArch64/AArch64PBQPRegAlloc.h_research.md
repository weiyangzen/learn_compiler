# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.h

Source group: `group-006406-04af4f69a18f`
Grouped report: `Docs/researches/groups/group-006406-04af4f69a18f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.h`

Purpose: declares the AArch64/Cortex-A57 PBQP register-allocation constraint object used to inject backend-specific costs into the generic PBQP allocator.

Important symbols/configuration:
- `class A57ChainingConstraint : public PBQPRAConstraint`: the backend constraint implementation.
- `void apply(PBQPRAGraph &G) override;`: main entry point invoked by the PBQP framework.
- `SmallSetVector<unsigned, 32> Chains;`: preserves active chain registers with deterministic iteration and uniqueness.
- `const TargetRegisterInfo *TRI;`: cached register-info pointer used by the implementation.
- Private helpers:
  - `addIntraChainConstraint(...)`
  - `addInterChainConstraint(...)`

Dependencies:
- `llvm/ADT/SetVector.h` for `SmallSetVector`.
- `llvm/CodeGen/PBQPRAConstraint.h` for the base class and graph types.
- Forward declaration of `TargetRegisterInfo` keeps the header light.

Integration role: this header is the interface boundary between AArch64 backend code and the generic PBQP register allocator infrastructure. It exposes only the constraint class; all policy details remain in the `.cpp`.

Risks:
- The header documents “A57 specific constraints” but does not expose any configuration knobs, so behavior is fixed at compile time.
- `TRI` is non-owning and initialized later in `apply`, so correct call sequencing is assumed by design.

Study notes:
- The public surface is intentionally minimal: one override plus private state/helpers.
- The comments define the conceptual split clearly: “intra-chain” means `parity(Rd) == parity(Ra)` preference; “inter-chain” means constraints between separate existing chains.
