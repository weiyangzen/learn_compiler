# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetCallingConv.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetCallingConv.h`
- Purpose: defines backend-side calling-convention argument metadata containers.
- Important symbols: `ISD::ArgFlagsTy`, `InputArg`, and `OutputArg`.
- `ArgFlagsTy` is a compact bitfield record for extension kind, passing mode (`inreg`, `sret`, `byval`, `byref`, `inalloca`, `preallocated`), Swift/CFG-specific markers, HVA markers, vararg-ness, pointer-ness, consecutive-reg grouping, memory/original alignment, aggregate size, and pointer address space.
- ABI/binary relevance: this is one of the core contracts between IR argument lowering and target calling-convention assignment. `MemAlign`, `OrigAlign`, byval/byref sizes, and split-part offsets directly affect generated ABI layout.
- Risks: bitfield size is fixed by `static_assert(sizeof(*this) == 4 * sizeof(unsigned))`; adding flags is layout-sensitive. `InputArg`/`OutputArg` track legalized `MVT` and original `EVT`/IR `Type*`, so consumers must not confuse legalized and source-level types.
- Study note: `PartOffset` and `OrigArgIndex` are essential for understanding split aggregates and multi-register arguments.
