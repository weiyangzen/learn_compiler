# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainerConstants.def

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainerConstants.def`
- Purpose: X-macro database for DXContainer-related enums, flags, and descriptive value sets.
- Important symbols/configuration: lists for `CONTAINER_PART`, `SHADER_FEATURE_FLAG`, root-signature flags, descriptor/range/static-sampler flags, parameter kinds, shader visibility, sampler filters, address modes, comparison funcs, border colors, DXIL module flags, PSV semantic/component/resource enums, and compiler version flags.
- Dependencies: included multiple times under different macro definitions by `DXContainer.h`; comments document external provenance from D3D12 and DXC.
- Integration role: prevents duplicated numeric tables across enum declarations, string tables, validators, and other generated helpers.
- Risks: numeric values are protocol-level constants. Any edit changes binary/tooling interoperability. There is at least one visibly duplicated semantic value (`CullPrimitive` and `Invalid` both at `30`), which may be intentional for sentinel behavior but is worth verifying in implementation.
- Study notes: this file is authoritative data, not logic. Read it alongside the consuming enum definitions in `DXContainer.h` to understand how the X-macro expansion is used.
