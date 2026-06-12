# Research: sources/linux/tools/testing/selftests/powerpc/alignment/Makefile

## Purpose
Builds the PowerPC alignment selftests for copy-first unaligned handling and the broader alignment-handler instruction matrix.

## Important APIs/Data Structures
`TEST_GEN_PROGS` lists `copy_first_unaligned` and `alignment_handler`; includes parent `lib.mk` and `flags.mk` with `top_srcdir` set for the selftest framework.

## Control Flow
Make expansion delegates compilation and installation to generic kselftest rules using the two C sources in the directory.

## Dependencies
Depends on the PowerPC selftest flags, shared lib.mk, compiler support for PowerPC inline assembly, and local C files.

## Integration Points
Integrated as the `alignment` child under the top-level PowerPC Makefile.

## Risks
The Makefile itself is low risk, but wrong inherited flags can break inline assembly or hide PowerPC-only build assumptions.

## Test/Build Signals
Successful build emits two test binaries; runtime pass/fail comes from the harness in each program.
