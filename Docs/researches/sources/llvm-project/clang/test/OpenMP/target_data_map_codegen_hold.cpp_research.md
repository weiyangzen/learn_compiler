# Research: sources/llvm-project/clang/test/OpenMP/target_data_map_codegen_hold.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_map_codegen_hold.cpp`
- Purpose: codegen test for the extension map modifier `ompx_hold` on `target data`.
- Important symbols/config:
  - Documents flag meanings in comments, especially `OMPX_HOLD = 0x2000`.
  - `foo(int)` exercises:
    - `map(ompx_hold, to: lb)`,
    - `map(always close ompx_hold, to: lb)`,
    - `map(ompx_hold, tofrom: arg)`,
    - mixed structured mappings where only some members carry `ompx_hold`.
  - Checks exact `@.offload_sizes*` / `@.offload_maptypes*` constants for PPC64LE and i386.
  - Full IR verifies begin/end mapper argument construction, including deep struct pointer chasing.
- Dependencies: `-fopenmp-extensions`, target-data mapper ABI, struct-member attach handling.
- Integration role: ensures the extension-specific bit is encoded and propagated through composite mappings.
- Risks: extension-only behavior; highly coupled to current map-flag bit assignments and pointer traversal order.
- Study notes: compare against `CK8/CK9` and `present` tests to see how modifier bits propagate differently.
