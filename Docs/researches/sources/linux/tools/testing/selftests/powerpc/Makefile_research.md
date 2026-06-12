# Research: sources/linux/tools/testing/selftests/powerpc/Makefile

## Purpose
Top-level dispatcher for PowerPC selftests. It normalizes `ARCH`, selects PowerPC subdirectories, and delegates build, run, install, emit-tests, clean, and tags operations.

## Important APIs/Data Structures
Key data is `SUB_DIRS`, containing alignment, benchmarks, cache_shape, copyloops, dexcr, dscr, eeh, and many other PowerPC suites. It overrides `RUN_TESTS`, `INSTALL_RULE`, and `CLEAN` after including shared make logic.

## Control Flow
When `ARCH` resolves to `powerpc`, `all` recurses into each subdirectory with an output path. Run/install/emit/clean loops do the same with target-specific `OUTPUT` and `COLLECTION` variables.

## Dependencies
Depends on GNU make, `../lib.mk`, local `flags.mk`, and each named subdirectory Makefile.

## Integration Points
This is the entry point for the PowerPC collection under Linux kselftest and sets the include/flag environment used by child suites.

## Risks
Architecture detection skips all work on non-PowerPC unless overridden. A failing subdirectory can stop or mark the broader collection depending on the recursive target.

## Test/Build Signals
Build signal is recursive completion for all selected `SUB_DIRS`; runtime signal is each child suite producing its own kselftest or subunit output.
