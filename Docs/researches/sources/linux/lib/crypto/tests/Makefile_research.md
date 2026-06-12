# Research: sources/linux/lib/crypto/tests/Makefile

## Purpose
This Makefile maps crypto library KUnit test configuration symbols to the object files built by Kbuild.

## Important APIs/Data Structures
It uses `obj-$(CONFIG_...) += ...` assignments for test objects including `aes_cbc_macs_kunit.o`, `blake2b_kunit.o`, `blake2s_kunit.o`, `sha1_kunit.o`, `sha224_kunit.o`, `sha256_kunit.o`, `sha384_kunit.o`, `sha512_kunit.o`, and others.

## Control Flow
Kbuild includes each object only when the corresponding Kconfig symbol is `y` or `m`.  SHA256 and SHA512 config options each build two object files because the tests cover both digest variants in the family.

## Dependencies
The file depends on Kconfig symbols defined by `tests/Kconfig`.  Source files included here depend on the corresponding crypto library headers and KUnit.

## Integration Points
This Makefile is consumed by the parent crypto library build.  It is the build bridge between test Kconfig selections and compiled KUnit suites.

## Risks
A missing object assignment makes a Kconfig test option ineffective.  A mismatched symbol name can silently skip a test.  Grouping SHA224/SHA256 and SHA384/SHA512 under one symbol must stay consistent with Kconfig help text.

## Test/Build Signals
Running a KUnit build with each config enabled should produce the listed object files.  `make W=1` or normal kernel test builds catch missing source/object names.
