# Research: sources/linux/arch/riscv/kernel/pi/Makefile

## Purpose
Defines build rules for the RISC-V position-independent early-boot helper objects under `arch/riscv/kernel/pi/`.

## Important APIs/Data Structures
- Rewrites `KBUILD_CFLAGS` for PIE, freestanding, no-stack-protector, no-unwind, medany code model, and no LTO.
- Applies `__NO_FORTIFY` to several early objects.
- Converts normal `.o` outputs into `.pi.o` via objcopy with `__pi_` symbol prefixes and `.init.pi` section prefixes.
- `obj-y` includes `cmdline_early.pi.o`, `fdt_early.pi.o`, `string.pi.o`, `ctype.pi.o`, `lib-fdt.pi.o`, `lib-fdt_ro.pi.o`, and `archrandom_early.pi.o`.

## Control Flow
No runtime logic exists here. During the build, the Makefile compiles selected early-support sources with restricted flags and then post-processes them into namespaced position-independent objects suitable for the early boot environment.

## Dependencies
Depends on the kernel build system, shared library sources under `lib/`, and the `pi` C sources in this subset.

## Integration Points
Produces the early boot helper objects used before the full kernel runtime is available, especially for early FDT parsing, command-line handling, and random seed extraction.

## Risks
- These objects run in a constrained pre-relocation environment, so the aggressive flag changes are part of their ABI; drifting build flags can introduce unsupported relocations or runtime dependencies.

## Test/Build Signals
- The `--prefix-symbols=__pi_` objcopy rule is the clearest artifact signal that these objects are isolated from the normal kernel namespace.
