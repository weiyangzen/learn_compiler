# Research: sources/linux/arch/powerpc/Kconfig

## Purpose
This is the main architecture Kconfig file for PowerPC. It defines architecture capabilities, page-randomization defaults, architecture-wide feature selections, and the central `config PPC` dependency graph that turns generic kernel facilities on or off for this architecture.

## Important APIs / Data Structures
The key data here is the dense set of Kconfig symbols: compiler-capability probes such as `CC_HAS_ELFV2`, `CC_HAS_PREFIXED`, and `CC_HAS_PCREL`; architectural mode selectors like `32BIT`, `64BIT`, and `MMU`; and the massive `config PPC` block that `select`s generic kernel capabilities ranging from BPF JIT support to tracing, MMU features, syscall wrappers, and debugging hooks.

## Control Flow
There is no runtime execution, but there is a strong configuration flow. Platform CPU-type config is sourced first, compiler-feature booleans are computed, then architecture defaults and feature selections cascade through `config PPC`. Enabling PowerPC therefore triggers a large transitive closure of generic kernel options.

## Dependencies
It depends on Kconfig language features, compiler-option probes, and many generic symbols from the rest of the kernel. It also sources `arch/powerpc/platforms/Kconfig.cputype` to anchor platform-specific branches.

## Integration Points
This file is the main handshake between the generic kernel configuration system and PowerPC implementation code. Build files, assembly sources, MMU code, tracing code, and boot wrappers all rely on the feature symbols selected here.

## Risks
Because `config PPC` force-selects a large number of generic facilities, incorrect selects can create build combinations that compile but do not actually work on some PowerPC subfamilies. Compiler-capability probes are also fragile: if toolchain behavior changes, the resulting flags and code paths may diverge from expectations.

## Test / Build Signals
`make menuconfig`, `oldconfig`, and architecture defconfig generation are the main configuration signals. Build success across 32-bit, 64-bit, big-endian, little-endian, Book3S, Book3E, and embedded platform variants is the practical validation surface.
