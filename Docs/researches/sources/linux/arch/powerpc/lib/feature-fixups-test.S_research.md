# Research: sources/linux/arch/powerpc/lib/feature-fixups-test.S

## Purpose
This file is a collection of assembly fixtures used to validate PowerPC feature-fixup patching logic. It does not implement production functionality; it defines code blocks, alternatives, and expected post-patch images for selftests.

## Important APIs/Data Structures
Its "interfaces" are global labels such as `ftr_fixup_test1`, `ftr_fixup_test*_orig`, `ftr_fixup_test*_alt`, `ftr_fixup_test*_expected`, `lwsync_fixup_test`, and the macro-generated `ftr_fixup_test_FTR_macros` / `FW_FTR_macros` symbols. The important structural mechanism is the family of `BEGIN_FTR_SECTION`, `FTR_SECTION_ELSE`, `ALT_FTR_SECTION_END`, and nested macro forms.

## Control Flow
There is no callable runtime control flow here beyond branch-containing test snippets. The file lays out alternative instruction sequences so that `feature-fixups.c` can compare original text against patched text, including cases for nop-filling, alternative replacement, branch translation, nested sections, lwsync replacement, and prefixed instruction handling.

## Dependencies
It depends on `asm/feature-fixups.h`, PowerPC opcode macros, synchronization helpers, and ABI compatibility macros.

## Integration Points
`feature-fixups.c` declares these labels as externs inside its selftest functions and uses them during `late_initcall(test_feature_fixups)`. The object is built only when `CONFIG_FTR_FIXUP_SELFTEST` is enabled.

## Risks
The file's value is representational accuracy. If the expected images or boundary labels drift from the assembler macro behavior, selftests would either fail spuriously or stop covering the intended corner cases.

## Test/Build Signals
This file is itself a test artifact. The makefile only includes it behind `CONFIG_FTR_FIXUP_SELFTEST`, and the paired selftest routines in `feature-fixups.c` are the direct runtime consumers.
