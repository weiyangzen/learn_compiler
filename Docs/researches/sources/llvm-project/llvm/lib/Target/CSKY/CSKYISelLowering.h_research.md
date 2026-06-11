# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.h

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.h`
- Purpose: declares the lowering surface for `CSKYTargetLowering`, including custom DAG lowering, call/return lowering, inline asm constraints, and target-specific address builders.
- Important symbols/configuration: the central helper is templated `getAddr`, which builds `CSKYISD::LOAD_ADDR` plus GOT adjustment/load depending on PIC/local/call state; the header also exposes the overload set for target nodes and target constant-pool values for globals, externals, jump tables, block addresses, and ordinary constpool entries.
- Integration, risks, study notes: this header is the map for where addressing, TLS, ABI, and inline-asm policy live; understanding `getAddr` is especially useful because it explains why constant-pool values and `GLOBAL_OFFSET_TABLE` materialization appear throughout the `.cpp`.
