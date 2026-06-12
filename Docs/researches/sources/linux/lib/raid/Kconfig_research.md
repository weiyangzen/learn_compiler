# Research: sources/linux/lib/raid/Kconfig

## Purpose
`raid/Kconfig` defines configuration symbols for the generic XOR block library, architecture-specific XOR implementations, and XOR KUnit tests.

## Important APIs/Data Structures
- `XOR_BLOCKS` controls building the XOR block library.
- `XOR_BLOCKS_ARCH` selects optimized architecture implementations when supported.
- `XOR_KUNIT_TEST` enables KUnit tests for `xor_gen`.

## Control Flow
Kconfig selects `XOR_BLOCKS_ARCH` by default for supported architectures when `XOR_BLOCKS` is enabled. The test option depends on both KUnit and XOR blocks and defaults to `KUNIT_ALL_TESTS`.

## Dependencies
The symbols depend on architecture feature symbols such as `ALPHA`, `ARM`, `ARM64`, `CPU_HAS_LSX`, `ALTIVEC`, `RISCV_ISA_V`, `SPARC`, `S390`, and x86 variants, plus `KUNIT` for tests.

## Integration Points
The corresponding RAID XOR Makefiles consume these symbols to choose generic, optimized, and test objects.

## Risks
Architecture defaults must match available source directories and compiler support. Enabling `XOR_KUNIT_TEST` without compatible build objects would surface as Kbuild failures.

## Test/Build Signals
Configuration tests should verify that supported architectures set `XOR_BLOCKS_ARCH`, that `XOR_KUNIT_TEST` appears only with KUnit and XOR enabled, and that selected objects match `raid/xor/Makefile`.

