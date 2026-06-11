# Research: sources/llvm-project/llvm/include/llvm/IR/DebugInfoFlags.def

Source group: `group-006199-0581b37ef751`
Grouped report: `Docs/researches/groups/group-006199-0581b37ef751_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DebugInfoFlags.def`
- Purpose: macro-definition file enumerating debug-info flag constants for `DINode::DIFlags` and `DISubprogram::DISPFlags`.
- Structure: requires caller-defined `HANDLE_DI_FLAG` and/or `HANDLE_DISP_FLAG`, then expands a single source of truth for flag names and bit values before undefining the macros.
- Important DI flags: visibility (`Private`, `Protected`, `Public`), structural/semantic markers (`FwdDecl`, `Virtual`, `Artificial`, `Prototyped`, `ObjectPointer`, `StaticMember`, `BitField`, `Thunk`, endianness flags, `AllCallsDescribed`, `NameIsSimplified`), and inheritance encodings packed into bits 16+.
- Important DISP flags: virtuality (`Virtual`, `PureVirtual`) plus subprogram properties like `LocalToUnit`, `Definition`, `Optimized`, `Pure`, `Recursive`, `MainSubprogram`, `Deleted`, and `ObjCDirect`.
- Special cases: `IndirectVirtualBase` is encoded as `Virtual | FwdDecl` rather than a unique bit; `Largest` helpers are conditionally emitted for bitmask-enum support and must track the highest defined bit.
- Dependencies/integration: this file is included by enum/bitmask declaration sites elsewhere; it is configuration data, not standalone code.
- Risks: bit-value collisions are intentional in places, so consumers must understand semantic composition; adding new flags requires updating the conditional `Largest` markers correctly.
- Study notes: treat this file as the canonical flag registry. When reading APIs in `DIBuilder.h` or metadata classes that accept `DINode::DIFlags`/`DISPFlags`, this is the meaning table.
