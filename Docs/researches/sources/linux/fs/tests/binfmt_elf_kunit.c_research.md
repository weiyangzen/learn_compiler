# Research: sources/linux/fs/tests/binfmt_elf_kunit.c

## Purpose
This KUnit test validates `total_mapping_size()` behavior for ELF program headers. It focuses on calculating the virtual-memory span covered by `PT_LOAD` segments while ignoring non-loadable headers and tolerating unordered load segments.

## Important APIs/data structures
The test constructs arrays of `struct elf_phdr` with `p_type`, `p_vaddr`, and `p_memsz`. It uses `KUNIT_EXPECT_EQ()` and registers `binfmt_elf_test_suite` with one case, `total_mapping_size_test()`.

## Control flow
`total_mapping_size_test()` first checks empty inputs and inputs without usable `PT_LOAD` headers, expecting size zero. It then defines a representative `/bin/mount` header set with multiple `PT_LOAD` ranges and an expected span of `0xE070`. Finally, it verifies that an unordered subset of the load headers produces the same total size.

## Dependencies
The test depends on KUnit and the ELF loader code that makes `total_mapping_size()` visible in this compilation context. It also depends on ELF constants such as `PT_LOAD`, `PT_INTERP`, `PT_PHDR`, and GNU program-header types.

## Integration points
The suite is named with `KBUILD_MODNAME`, so it integrates with the kernel test module naming. It directly exercises a binfmt ELF helper used by executable loading and mapping layout decisions.

## Risks
The test only validates selected segment layouts, not overflow-heavy or architecture-specific ELF constraints. If `total_mapping_size()` visibility changes, this test may require include or build adjustments.

## Test/build signals
The main signal is a passing KUnit suite. Failures indicate that `total_mapping_size()` mishandles empty inputs, non-load headers, expected span calculation, or ordering independence.
