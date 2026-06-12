# Research: sources/linux/lib/raid/xor/Makefile

## Purpose
`raid/xor/Makefile` selects generic and architecture-optimized XOR implementation objects and descends into XOR tests.

## Important APIs/Data Structures
- `ccflags-y += -I $(src)` exposes local headers.
- `obj-$(CONFIG_XOR_BLOCKS) += xor.o` builds the aggregate XOR object.
- `xor-y` lists generic implementations such as `xor-core.o`, register variants, and prefetch variants.
- `xor-$(CONFIG_...)` adds architecture-specific SIMD or assembly-backed objects.

## Control Flow
Kbuild composes `xor.o` from generic objects plus any architecture-selected objects. If `CONFIG_XOR_BLOCKS_ARCH=y`, `xor-core.o` receives an include path for `$(SRCARCH)`. The file always descends into `tests/`. ARM, ARM64, and PowerPC entries adjust FPU/compiler flags for vector code.

## Dependencies
The rules depend on Kconfig symbols from `raid/Kconfig` and architecture feature symbols. Some objects depend on compiler support for NEON, AltiVec, AVX/SSE/MMX, or other architecture-specific instruction sets.

## Integration Points
The XOR library is used by RAID and parity code paths. Architecture-specific objects override or supplement generic routines for better throughput, while tests validate the generated XOR behavior.

## Risks
Incorrect feature symbols or compiler flags can build vector code with the wrong ABI. The unconditional `obj-y += tests/` means test subtree build metadata must remain valid even when XOR blocks are disabled. Include-path selection for `CONFIG_XOR_BLOCKS_ARCH` must match actual architecture directories.

## Test/Build Signals
Build matrix coverage should include generic-only, each optimized architecture family, FPU flag removal paths, and `CONFIG_XOR_KUNIT_TEST`. Successful builds produce `xor.o` with the expected object composition for the target architecture.

