# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/Makefile

## Purpose
Builds and registers the PowerPC NX-GZIP compression/decompression selftest binaries and wrapper script.

## Important APIs/Data Structures
Defines `TEST_GEN_FILES := gzfht_test gunz_test`, `TEST_PROGS := nx-gzip-test.sh`, and CFLAGS `-O3 -m64 -I./include -I../include`. Declares that generated files depend on `gzip_vas.c` and `../utils.c`.

## Control Flow
The kselftest make flow compiles the compression and decompression test programs with shared VAS/NX support and runs the shell wrapper as the public test entry.

## Dependencies
Depends on `../../lib.mk`, `../flags.mk`, local include headers, `gzip_vas.c`, and shared PowerPC utilities.

## Integration Points
Connects low-level NX hardware tests to kselftest by building helper binaries while the script handles environment checks and invocation.

## Risks
Hardware and `/dev/crypto/nx-gzip` availability are runtime requirements. Header/include drift can break both generated binaries simultaneously because they share the same VAS implementation.

## Test/Build Signals
Successful build creates `gzfht_test` and `gunz_test`; wrapper pass means the device was accessible and compression/decompression validation completed.
