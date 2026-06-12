# Research: sources/linux/scripts/Makefile.clang

## Purpose
`Makefile.clang` configures Clang target and integrated-assembler flags for kernel builds.

## Important APIs/data structures
It maps `SRCARCH`/`SUBARCH` to `CLANG_TARGET_FLAGS_*`, appends `--target=...`, chooses `-fintegrated-as` or `-fno-integrated-as`, optionally sets GCC toolchain prefix, and exports `CLANG_FLAGS`.

## Control flow
The makefile chooses the target triple, errors if no mapping exists, adds assembler mode flags based on `LLVM_IAS`, enables strict unknown/ignored-option diagnostics, appends flags to `KBUILD_CPPFLAGS`, and exports them.

## Dependencies
It depends on Clang, `CROSS_COMPILE` tools when external assembler mode is used, and architecture mappings.

## Integration points
Compiler probes, C builds, assembler probes, and Kconfig checks consume `CLANG_FLAGS`.

## Risks
An unmapped architecture stops the build. External assembler mode assumes a discoverable `$(CROSS_COMPILE)elfedit` path.

## Test/build signals
Compile commands should include the correct `--target`, selected IAS flag, and strict Clang option warnings.
