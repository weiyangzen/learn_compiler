# Research: sources/linux/kernel/module/version.c

## Purpose
This file implements module symbol version checking. It compares module-provided CRCs against exported symbol CRCs, supports extended version sections for long names, checks `module_layout`, and compares vermagic strings.

## Important APIs/Data Structures
Important APIs are `check_version()`, `check_modstruct_version()`, `same_magic()`, `modversion_ext_start()`, `modversion_ext_advance()`, and exported `module_layout()`. Data structures include `struct modversion_info`, `struct modversion_info_ext`, `struct load_info`, exported symbol CRC pointers, and version section indices.

## Control Flow
`check_version()` returns success when the exporting symbol lacks CRCs, when extended CRC/name entries match, or when basic `__versions` entries match. Missing version sections can be allowed only through forced loading. CRC mismatch logs a disagreement and fails. `check_modstruct_version()` finds the kernel’s `module_layout` symbol and verifies it. `same_magic()` compares full vermagic or ignores the leading kernel version when CRCs are present. Extended iteration starts from cached CRC/name sections and advances through NUL-terminated names.

## Dependencies
The file depends on symbol lookup from `main.c`, module force-load policy, ELF section addresses, print/log helpers, and `CONFIG_MODVERSIONS` build selection.

## Integration Points
`early_mod_check()` calls `check_modstruct_version()` and `check_modinfo()` uses `same_magic()`. `resolve_symbol()` calls `check_version()` for each undefined symbol resolved to an export. `module_layout()` is exported specifically to generate a version signature for module ABI structures.

## Risks
Incorrect section validation before this file runs could make extended name iteration unsafe, so `main.c` validates paired extended version sections first. Forced loading bypasses missing versions and taints the kernel. CRC mismatch handling is central to ABI safety.

## Test/Build Signals
Build inclusion requires `CONFIG_MODVERSIONS`. Runtime signals include warnings for CRC disagreement, missing version entries, bad vermagic, and successful loading of modules with matching basic or extended modversion sections.
