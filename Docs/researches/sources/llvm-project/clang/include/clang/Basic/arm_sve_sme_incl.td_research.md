# Research: sources/llvm-project/clang/include/clang/Basic/arm_sve_sme_incl.td

Source group: `group-004797-944c3e2fd9f5`
Grouped report: `Docs/researches/groups/group-004797-944c3e2fd9f5_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_sve_sme_incl.td`
- Purpose: shared TableGen schema for both ARM SVE and SME builtin definition files.
- Important symbols/configuration:
  - The long header comment is the type system: it defines typespec letters (`c/s/i/l/f/h/d/b/m`), typespec modifiers (`P/U/Q`), and prototype modifiers (`d/p/c/P/s/a/R/r/@/.../{/}`).
  - `MergeType` encodes builtin merge policy and suffix generation: `MergeNone`, `MergeAny`, `MergeOp1`, `MergeZero`, plus explicit-generation variants `MergeAnyExp` and `MergeZeroExp`.
  - `EltType`, `MemEltType`, and especially `FlagType` are the core metadata enums used everywhere else.
  - `FlagType` values are bitmasks and the comment explicitly says they must stay in sync with `utils/TableGen/SveEmitter.h` and `include/clang/Basic/TargetBuiltins.h`.
  - Base record classes:
    - `Inst`: full schema for a builtin definition.
    - `SInst`: convenience wrapper for signed/unsigned-suffixed instructions.
    - `MInst`: convenience wrapper for memory instructions with a memory element type.
  - `InvalidMode` is the empty-string sentinel used to disable one side of SVE/SME gating.
- Dependencies:
  - Includes `arm_immcheck_incl.td`, so immediate-check definitions live outside this file.
  - Coupled to the TableGen emitter and Clang builtin flag consumers via the shared bitmask contract.
- Integration role:
  - This file is the contract layer between human-authored `.td` builtin inventories and the generator/lowering code that consumes them.
  - It standardizes naming, type encodings, feature guards, merge-policy handling, and semantic flags so large files like `arm_sve.td` can stay mostly declarative.
- Risks:
  - The string encodings are compact and non-self-validating; one wrong character changes ABI shape or overload behavior.
  - Bitmask sync is a hard compatibility requirement; adding/reordering flags here without matching downstream code would silently corrupt emitted builtins.
  - `SInst`/`MInst` convenience layers hide defaults, which is concise but can obscure behavior during review.
- Study notes:
  - This is the file to learn first before reading `arm_sve.td`.
  - The comments are effectively the DSL specification.
  - When decoding a builtin in `arm_sve.td`, map `Name`, `Prototype`, `Types`, `Flags`, `ImmChecks`, and `MemEltType` back to these definitions.
