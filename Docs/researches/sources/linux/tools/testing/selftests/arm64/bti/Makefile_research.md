# Research: sources/linux/tools/testing/selftests/arm64/bti/Makefile

## Purpose
This Makefile builds freestanding static Branch Target Identification test binaries with and without BTI annotations.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := btitest nobtitest`, BTI and non-BTI compiler flag sets, common freestanding flags, object lists for both binaries, and pattern rules for C and assembly objects.

## Control Flow
Objects ending in `-bti.o` are compiled with `-mbranch-protection=standard -DBTI=1`; objects ending in `-nobti.o` use `-mbranch-protection=none -DBTI=0`. Both binaries are statically linked with `-nostdlib`, then kselftest `lib.mk` handles integration.

## Dependencies
The build depends on an arm64 compiler supporting branch-protection flags, freestanding static linking, and local BTI runtime sources.

## Integration Points
The parent arm64 Makefile invokes this as the `bti` subtarget. The generated binaries test kernel BTI enforcement without relying on dynamic loader BTI support.

## Risks
Toolchain support for BTI flags varies. Static freestanding linking means all required syscall/runtime helpers must be provided locally.

## Test/Build Signals
Successful build emits `btitest` and `nobtitest`. Compile errors often indicate unsupported branch-protection flags or missing arm64 headers.
