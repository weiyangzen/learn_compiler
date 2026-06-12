# Research: sources/linux/arch/x86/mm/pat/Makefile

## Purpose
This Makefile defines the x86 PAT-related compilation units. It is the build-time switchboard for the page-attribute and memtype tracking implementation under `arch/x86/mm/pat/`.

## Important APIs/data structures
- `obj-y := set_memory.o memtype.o` makes the core CPA and PAT memtype logic unconditional for this directory.
- `obj-$(CONFIG_X86_PAT) += memtype_interval.o` adds the interval-tree-backed memtype tracker only when PAT is enabled.

## Control flow
- During Kbuild evaluation, the file always contributes `set_memory.o` and `memtype.o`.
- If `CONFIG_X86_PAT=y`, `memtype_interval.o` is linked in and satisfies the interval-tree hooks declared in `memtype.h`.
- If PAT is disabled, the inline stubs in `memtype.h` cover the missing tracker implementation.

## Dependencies
- Directly coordinates the implementation split between `set_memory.c`, `memtype.c`, `memtype.h`, and `memtype_interval.c`.
- Depends on Kconfig symbol `CONFIG_X86_PAT`.

## Integration points
- `set_memory.c` includes `cpa-test.c` internally under `CONFIG_CPA_DEBUG`, but that file is not listed here because it is not a standalone object.
- `memtype.c` compiles in both PAT and non-PAT builds; this Makefile determines whether interval-tree support exists underneath it.

## Risks
- The unconditional build of `memtype.o` means non-PAT behavior must stay correct behind runtime/config guards.
- If declarations in `memtype.h` drift from the conditional object list here, link failures or silent stub usage can occur.

## Test/build signals
- The primary signal is successful object selection during `arch/x86/mm/pat` build.
- PAT-enabled builds should produce `memtype_interval.o`; PAT-disabled builds should not.
- No direct tests live in the Makefile; validation comes from downstream compilation and PAT runtime behavior.
