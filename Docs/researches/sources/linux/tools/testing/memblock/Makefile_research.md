# Research: sources/linux/tools/testing/memblock/Makefile

## Purpose
Builds the user-space memblock simulator test binary under `tools/testing/memblock`.

## Important APIs/data structures
Defines `CFLAGS`, `LDFLAGS`, `TARGETS=main`, object groups `TEST_OFILES`, `DEP_OFILES`, `OFILES`, and `EXTR_SRC=../../../mm/memblock.c`. Targets include `main`, `include`, `memblock.c`, `clean`, and `help`.

## Control flow
The default target links `main` from simulator, dependency, and test objects. The `include` target creates local symlinks for kernel headers and x86 asm headers; `memblock.c` symlinks the real kernel implementation. It includes `scripts/Makefile.include` to process user feature flags.

## Dependencies
Requires a C compiler, AddressSanitizer, UndefinedBehaviorSanitizer, liburcu development headers via included test code, Linux kernel headers under `sources/linux`, and standard make behavior.

## Integration points
Pulls production `mm/memblock.c` into a user-space harness and uses local shim headers under `tools/testing/memblock/linux` and `asm`. Test entry is `main.c` and test objects under `tests/`.

## Risks
Symlink creation assumes relative paths and an x86 asm header source. `BUILD=32` and `32BIT_PHYS_ADDR_T=1` both add `-m32`, so 32-bit system libraries must be installed. Sanitizer requirements can break minimal environments.

## Test/build signals
`make -C tools/testing/memblock` should produce `main`; `make clean` removes generated binary, objects, and symlinks. `make help` documents simulator options.
