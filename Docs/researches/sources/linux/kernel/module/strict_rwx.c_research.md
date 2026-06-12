# Research: sources/linux/kernel/module/strict_rwx.c

## Purpose
This file applies and validates module memory permissions. It enforces no writable-executable sections, marks text executable/read-only, marks data non-executable, and transitions rodata or ro-after-init areas to read-only.

## Important APIs/Data Structures
Important APIs are `module_enable_text_rox()`, `module_enable_rodata_ro()`, `module_enable_rodata_ro_after_init()`, `module_enable_data_nx()`, `module_enforce_rwx_sections()`, and `module_mark_ro_after_init()`. It operates on `struct module_memory`, `enum mod_mem_type`, ELF section headers, `SHF_WRITE`, `SHF_EXECINSTR`, and `SHF_RO_AFTER_INIT`.

## Control Flow
Before layout, `module_enforce_rwx_sections()` scans ELF sections and rejects any section that is both writable and executable under strict RWX. `module_mark_ro_after_init()` tags named sections such as `.data..ro_after_init` and `__jump_table` for ro-after-init placement. After relocation, `complete_formation()` calls the enable helpers to set rodata read-only, data NX, and text executable/read-only. After module init, `do_init_module()` calls the ro-after-init transition.

## Dependencies
The file depends on vmalloc permission reset helpers, set_memory APIs, execmem ROX restoration, `rodata_enabled`, and strict module RWX configuration.

## Integration Points
`main.c` calls these helpers during layout and formation. The section tagging influences `layout_sections()` because it routes `SHF_RO_AFTER_INIT` sections into `MOD_RO_AFTER_INIT`.

## Risks
Permission changes can fail by architecture or mapping state, and failures abort or warn depending on stage. Incorrect section tagging can leave data writable too long or incorrectly read-only. Configurations using ROX execmem need `execmem_restore_rox()` instead of generic set_memory transitions.

## Test/Build Signals
Runtime failure logs include invalid WRITE|EXEC section errors or warnings that ro-after-init data might still be writable. Successful module load under `CONFIG_STRICT_MODULE_RWX` validates section permissions and memory transitions.
