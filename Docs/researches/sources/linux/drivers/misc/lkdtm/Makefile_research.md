# Research: sources/linux/drivers/misc/lkdtm/Makefile

## Purpose

This Makefile builds the Linux Kernel Dump Test Module from multiple test-category objects and applies special build rules for LKDTM's rodata test object.

## Important APIs/Data Structures

- `obj-$(CONFIG_LKDTM) += lkdtm.o` declares the composite LKDTM object.
- `lkdtm-$(CONFIG_LKDTM) += ...` adds category objects such as `core.o`, `bugs.o`, `heap.o`, `perms.o`, `refcount.o`, `usercopy.o`, `kstack_erase.o`, `cfi.o`, and `fortify.o`.
- `lkdtm-$(CONFIG_PPC_64S_HASH_MMU) += powerpc.o` adds a platform-specific category when enabled.
- `OBJCOPYFLAGS_rodata_objcopy.o` renames `.noinstr.text` to `.rodata` for rodata permission testing.
- `CFLAGS_REMOVE_rodata.o` removes LTO, rethunk, and CFI flags from the rodata object.

## Control Flow

- Kbuild links enabled LKDTM category objects into `lkdtm.o`.
- The explicit rule builds `rodata_objcopy.o` from `rodata.o` using `objcopy` with custom section-renaming flags.
- Sanitizer and compiler-flag overrides keep specific tests from being transformed in ways that would invalidate their intended behavior.

## Dependencies

- Depends on `CONFIG_LKDTM` and standard kbuild composite-object behavior.
- The rodata test depends on objcopy support and section naming expectations.
- PowerPC-specific code is conditional on `CONFIG_PPC_64S_HASH_MMU`.

## Integration Points

- `bugs.c` and `cfi.c` from this work item are linked into the LKDTM module through this file.
- LKDTM core code discovers category-provided `crashtype_category` objects from the compiled category files.

## Risks

- Removing mitigation flags from rodata objects is intentional for tests, but similar changes to other objects could reduce test validity.
- The objcopy rule is sensitive to section names and kbuild target dependencies.
- Adding a new LKDTM source file requires adding it here or it will not be available at runtime.

## Test/Build Signals

- `CONFIG_LKDTM=y` or `m` should build the composite `lkdtm` object.
- Build logs should show generation of `rodata_objcopy.o` through objcopy.
- Runtime LKDTM crashtype lists should include categories from every object listed here.
