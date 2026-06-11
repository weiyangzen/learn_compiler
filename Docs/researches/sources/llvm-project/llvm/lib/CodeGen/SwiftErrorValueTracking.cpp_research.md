# Research: sources/llvm-project/llvm/lib/CodeGen/SwiftErrorValueTracking.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SwiftErrorValueTracking.cpp`
Purpose: limited mem2reg-style tracker that maps `swifterror` values from memory locations to virtual registers across the machine CFG.

Important symbols/configuration:
- Maps:
  - `VRegDefMap[(MBB, Value)]` for current downward-exposed defs.
  - `VRegUpwardsUse[(MBB, Value)]` for upward-exposed uses needing copies/phis.
  - `VRegDefUses[(Instruction,use/def bit)]` for per-IR-instruction vregs.
- Setup flow: `setFunction()`, `createEntriesInEntryBlock()`, `preassignVRegs()`, `propagateVRegs()`.
- `propagateVRegs()` inserts `COPY`, `PHI`, or `IMPLICIT_DEF` MIs as needed.

Dependencies:
- Target support via `TargetLowering::supportSwiftError()` and pointer register class lookup.
- Machine register creation/building APIs.

Integration role:
- Bridges IR `swifterror` semantics into explicit machine SSA values for later lowering/isel.
- Handles function swifterror arguments and `alloca`s marked `swiftalloc`/`swifterror` visible here.

Risks:
- Entire mechanism is target-gated; unsupported targets silently bypass it.
- Self-edges and unreachable blocks require special handling; unreachable upward uses get `IMPLICIT_DEF`.
- Assumes only one swifterror argument.

Study notes:
- `preassignVRegs()` classifies call-site swifterror args as both use and def; that is central to correctness.
- This is CFG-sensitive SSA construction, but limited to a very small domain of values.
