# Research: sources/linux/tools/objtool/klp-post-link.c

## Purpose
Implements the final livepatch post-link step: convert `__klp_relocs` intermediate records into real livepatch relocation sections and mark involved symbols with livepatch ELF metadata.

## Important APIs/Data Structures
- `fix_klp_relocs(struct elf *elf)` processes every `struct klp_reloc` in `KLP_RELOCS_SEC`.
- Uses `.symtab`, generated `.klp.sym.*` symbols, and final `.klp.rela.<module>.<section>` relocation sections.
- `cmd_klp_post_link()` is the command entry point.

## Control Flow
The command opens one linked module object read/write. `fix_klp_relocs()` finds `__klp_relocs`, resolves each stored offset and KLP symbol via relocations, creates or reuses a KLP RELA section for the target base section, emits the final relocation, updates the KLP symbol to `SHN_LIVEPATCH`, disables the original placeholder relocation by setting its type to zero, writes the ELF, and closes it.

## Dependencies
Depends on objtool ELF helpers, KLP constants, checked string formatting, GElf symbol updates, and livepatch external definitions.

## Integration Points
Runs after normal module linking, following `objtool klp diff`. It works around linker inability to preserve livepatch section/symbol semantics during the main link.

## Risks
Malformed `__klp_relocs` or missing relocation records cause hard errors. The parser assumes KLP symbol names begin with the expected prefix and contain a module component. It temporarily swaps `sec->rsec` to create relocations, so preserving the original relation is critical.

## Test/Build Signals
Successful post-link output contains `.klp.rela.*` sections with `SHF_RELA_LIVEPATCH` and symbols marked `SHN_LIVEPATCH`. Errors include missing `.symtab`, malformed `__klp_relocs`, and `gelf_update_sym()` failures.
