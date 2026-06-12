# Research: sources/linux/include/linux/codetag.h

## Purpose
This header defines the code-tagging framework interface for placing metadata records in special ELF sections and iterating them at runtime.

## Important APIs/Data Structures
`struct codetag` records flags, line number, module name, function, and filename. `struct codetag_type_desc` describes a tag section and module lifecycle callbacks. `struct codetag_iterator` tracks iteration state. Macros include section-name prefixes, `CODETAG_FLAG_INACCURATE`, `CT_MODULE_NAME`, and `CODE_TAG_INIT`.

## Control Flow
Code sites instantiate tags in a special section using `CODE_TAG_INIT`. A tag type registers with `codetag_register_type()`, iterates tags with `codetag_get_ct_iter()` and `codetag_next_ct()`, and formats tags with `codetag_to_text()`. Module load/unload hooks allocate, register, replace, or free module tag sections when configured.

## Dependencies
It depends on Linux types, modules, `seq_buf`, and `CONFIG_CODE_TAGGING`/`CONFIG_MODULES` for module section management.

## Integration Points
The framework integrates compiler/linker section placement, kernel module loading, and runtime diagnostics or accounting systems that need stable source-location metadata.

## Risks
Section names and tag sizes must match the registered type. Module section memory management is configuration-dependent; stubs return false/NULL/success when disabled. Source metadata can be inaccurate when `CODETAG_FLAG_INACCURATE` is set.

## Test/Build Signals
Build signals include special-section symbols and module callback availability. Runtime signals include successful type registration, complete iteration across built-in and module tags, and correct text formatting of source locations.
