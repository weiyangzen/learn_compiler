# Research: sources/llvm-project/libc/startup/linux/x86_64/irelative.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/linux/x86_64/irelative.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Primary callable(s): `void apply_irelative_relocs(intptr_t base, unsigned long /*hwcap*/,
                            unsigned long /*hwcap2*/)`.

## Control Flow
Walks architecture relocation records between linker-provided IRELATIVE boundaries, invokes resolver functions with hardware capability inputs where applicable, and writes resolved addresses back to relocation targets.

## Dependencies
Includes: `startup/linux/irelative.h`, `hdr/elf_macros.h`, `hdr/elf_proxy.h`, `hdr/link_macros.h`, `src/__support/macros/config.h`.

## Integration Points
Called by `do_start.cpp` before TLS and constructors; declaration lives in `startup/linux/irelative.h`.

## Risks
Relocation type filtering and base-address arithmetic are architecture-specific and can corrupt startup memory if wrong.

## Test/Build Signals
Signals are ifunc-enabled startup binaries and architecture-specific relocation tests.
