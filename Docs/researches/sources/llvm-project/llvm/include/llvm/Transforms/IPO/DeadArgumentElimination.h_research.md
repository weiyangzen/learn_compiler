# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/DeadArgumentElimination.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/DeadArgumentElimination.h`
- Purpose: substantial IPO pass for deleting dead function arguments and dead return values, including transitive propagation across calls.
- Important symbols: `RetOrArg` abstracts either an argument or return slot; `Liveness` tracks `Live` vs `MaybeLive`; `Uses`, `LiveValues`, `FrozenFunctions`, `FrozenRetTyFunctions`, and `ShouldHackArguments` encode the analysis/mutation state.
- Dependencies/integration: uses `Function`, `Use`, `Value`, `Twine`, `SmallVector`, `std::multimap`, `std::set`; runs as a module pass and rewrites both callees and callers (`removeDeadArgumentsFromCallers`, `deleteDeadVarargs`).
- Risks/study notes: freezing logic is central because musttail, external ABI, or return-type constraints can block rewrites; `RetOrArg::operator<`/`==` are critical for map/set stability; `ShouldHackArguments` is explicitly a bugpoint-oriented mode, so not normal optimization behavior.
