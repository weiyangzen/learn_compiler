# Research: sources/linux/tools/include/linux/btf_ids.h

## Purpose
Defines structures and macros for emitting or stubbing BTF ID lists and sets in tools builds.

## Important APIs/data structures
`struct btf_id_set`, `struct btf_id_set8`, `BTF_ID_LIST`, `BTF_ID`, `BTF_ID_UNUSED`, `BTF_SET_START`, `BTF_SET_END`, global variants, socket/tracing type enums, and external ID arrays.

## Control flow
With `CONFIG_DEBUG_INFO_BTF`, macros emit assembler records into `.BTF_ids` with local labels and relocations. Without it, macros create unused placeholder arrays or zeroed sets so code compiles without BTF sections.

## Dependencies
Includes `linux/types.h` and, for BTF-enabled builds, `linux/compiler.h` for token pasting.

## Integration points
Used by BPF/tracing-related code that references BTF type IDs while allowing tools builds to disable actual BTF emission.

## Risks
Stub mode provides no meaningful IDs. The assembler-emission path is sensitive to symbol names, section layout, and compiler support for inline asm.

## Test/build signals
Build once with and once without `CONFIG_DEBUG_INFO_BTF`; inspect object sections for `.BTF_ids` when enabled.
