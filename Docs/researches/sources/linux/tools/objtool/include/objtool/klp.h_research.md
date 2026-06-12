# Research: sources/linux/tools/objtool/include/objtool/klp.h

## Purpose
Defines objtool livepatch constants, intermediate relocation records, and command entry points for KLP diff and post-link processing.

## Important APIs/Data Structures
- `SHF_RELA_LIVEPATCH` and `SHN_LIVEPATCH` encode livepatch-specific ELF section/symbol metadata.
- `KLP_OBJECTS_SEC`, `KLP_FUNCS_SEC`, `KLP_RELOCS_SEC`, and `KLP_STRINGS_SEC` name generated intermediate sections.
- `struct klp_reloc` stores an intermediate relocation target offset, symbol pointer, and relocation type.
- `cmd_klp_diff()` and `cmd_klp_post_link()` are command entry points.

## Control Flow
`klp-diff` creates intermediate livepatch sections and `__klp_relocs`; after module link, `klp-post-link` converts those intermediate records into final livepatch relocation sections and livepatch symbols.

## Dependencies
Uses Linux integer typedefs and livepatch ELF conventions. Implementations rely on objtool ELF and warning infrastructure.

## Integration Points
Included by KLP command implementations and the objtool command dispatcher. The generated sections are consumed by livepatch module init code and kernel livepatch relocation handling.

## Risks
Section names and ELF constants are ABI-sensitive. Linker limitations are the reason for the intermediate section design; bypassing it risks losing `SHN_LIVEPATCH` or corrupting relocation layout.

## Test/Build Signals
KLP builds should produce `.init.klp_objects`, `.init.klp_funcs`, `__klp_relocs`, then final `.klp.rela.*` sections after post-link. Missing or malformed generated sections surface as objtool KLP errors.
