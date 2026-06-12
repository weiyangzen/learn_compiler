# Research: sources/linux/arch/x86/power/hibernate.c

## Purpose
This file contains x86-common hibernation metadata handling, restore-header validation, and relocation of the minimal restore trampoline.

## Important APIs/Data Structures
- Global restore variables `restore_jump_address`, `jump_address_phys`, `restore_cr3`, `temp_pgt`, and `relocated_restore_code` are shared with the assembly resume path.
- `struct restore_data_record` defines the architecture-specific image header payload.
- `arch_hibernation_header_save()` and `arch_hibernation_header_restore()` write and validate the saved restore metadata.
- `relocate_restore_code()` copies `core_restore_code` to a safe page and marks it executable.
- `arch_resume_nosmt()` handles SMT sibling rescan when the resumed kernel wants SMT disabled.

## Control Flow
- Header-save records the magic, restore entry, physical entry, sanitized CR3, and an E820 CRC.
- Header-restore checks the magic and E820 CRC before accepting the image.
- Before actual resume, `relocate_restore_code()` copies the tiny restore trampoline to a safe page and clears NX on the mapping so the assembly path can execute it.

## Dependencies
- Depends on x86 paging helpers, the firmware E820 table, and assembly symbols such as `restore_registers` and `core_restore_code`.

## Integration Points
- Serves as the common C-side glue shared by both 32-bit and 64-bit hibernation-resume paths.

## Risks
- E820 CRC mismatch intentionally blocks resume because restoring against a changed memory map is unsafe.
- Executability fixups touch live page tables and must match the current paging mode.

## Test/Build Signals
- Built with `CONFIG_HIBERNATION`.
- Runtime failures print explicit header-format or inconsistent-memory-map errors.
