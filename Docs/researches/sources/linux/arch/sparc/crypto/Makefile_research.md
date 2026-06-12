# Research: sources/linux/arch/sparc/crypto/Makefile

## Purpose
This make fragment defines architecture-specific build flags, targets, or object selection for the referenced subtree. The file itself describes the focus as: Arch-specific CryptoAPI modules..

## Important APIs And Data Structures
Build control variables or targets include `obj-$(CONFIG_CRYPTO_AES_SPARC64)`, `obj-$(CONFIG_CRYPTO_CAMELLIA_SPARC64)`, `aes-sparc64-y`, `camellia-sparc64-y`. Explicit make targets include `aes-sparc64-y`, `camellia-sparc64-y`.

## Control Flow
Control flow is make-driven: variable assignments establish toolchain flags, conditional blocks gate 32-bit versus 64-bit behavior, and explicit targets hand work to subdirectory builds or packaging rules.

## Dependencies
It also depends on Kbuild variables, the active toolchain, and subdirectory targets referenced by `$(MAKE) $(build)=...` invocations.

## Integration Points
This file integrates with the top-level kernel build through Kbuild variable expansion and named targets such as `zImage`, `install`, or subdirectory library/object lists.

## Risks
Incorrect flags or target wiring can break the entire architecture build or subtly change ABI and code-generation assumptions.

## Test/Build Signals
Build signals are the explicit targets, object lists, and compiler/linker flags declared here; regressions usually surface as compile, link, or image-packaging failures in the SPARC build.
