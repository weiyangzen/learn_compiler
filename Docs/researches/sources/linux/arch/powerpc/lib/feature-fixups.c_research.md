# Research: sources/linux/arch/powerpc/lib/feature-fixups.c

## Purpose
This file is the architecture-level runtime patching controller for PowerPC feature alternatives and speculation-mitigation fixups. It applies CPU, MMU, firmware, and security-specific instruction replacements during boot and, for some mitigations, at runtime.

## Important APIs/Data Structures
The central data structure is `struct fixup_entry`, which stores masks, values, and offsets for original and alternate instruction regions. Important APIs include `do_feature_fixups()`, `do_stf_barrier_fixups()`, `do_uaccess_flush_fixups()`, `do_entry_flush_fixups()`, `do_rfi_flush_fixups()`, `do_barrier_nospec_fixups()`, `do_lwsync_fixups()`, `apply_feature_fixups()`, `update_mmu_feature_fixups()`, and `setup_feature_keys()`. The file also exports `static_key_feature_checks_initialized`.

## Control Flow
Boot-time patching starts in `apply_feature_fixups()`, which snapshots current CPU/MMU/firmware feature bits and patches registered alternative sections. `patch_feature_section_mask()` decides whether to keep the primary section, copy an alternate section, or fill trailing instructions with nops, translating relative branches when necessary. Runtime mitigation updates use `do_patch_fixups()` and, for dangerous entry/exit sequences, `stop_machine()` plus `interrupt_exit_not_reentrant` static-key coordination. Selftests construct synthetic `fixup_entry` records and compare test sections against expected images during a late initcall.

## Dependencies
It depends directly on `code-patching.c` helpers, jump labels, CPU/MMU feature tables, firmware feature state, security mitigation enums, and linker-defined fixup sections.

## Integration Points
This file is the policy layer above raw text patching. It drives runtime code selection for many assembly files in this directory, initializes feature-based static keys, and validates patching behavior against `feature-fixups-test.S`.

## Risks
The code is highly sensitive to branch relocation correctness, init-text lifetime, and cross-CPU execution safety. Runtime mitigation patching intentionally changes interrupt entry/exit code, so ordering bugs are high impact.

## Test/Build Signals
The makefile disables stack protector, ftrace flags, KASAN, and KCSAN for this object. `check_features()` and `test_feature_fixups()` are both `late_initcall`s, and `CONFIG_FTR_FIXUP_SELFTEST` enables a broad set of assembly-backed validation cases.
