# Research: sources/linux/arch/arm64/crypto/Makefile

## Purpose
This Makefile maps arm64 crypto Kconfig symbols to the object files that implement each accelerated algorithm family.

## Important APIs/data structures
It uses the standard `obj-$(CONFIG_...) += module.o` pattern and per-module composite lists such as `aes-ce-ccm-y := aes-ce-ccm-glue.o aes-ce-ccm-core.o`. The notable AES outputs are `aes-ce-blk.o`, `aes-neon-blk.o`, `aes-neon-bs.o`, and `aes-ce-ccm.o`.

## Control flow
Kbuild evaluates enabled config symbols, collects the matching composite objects, and links each accelerated crypto module from the listed glue and core pieces.

## Dependencies
It depends directly on the Kconfig symbols in `arch/arm64/crypto/Kconfig` and on the named source files existing and exporting the expected module init and algorithm registration logic.

## Integration points
This file is the build-layer bridge between Kconfig selection and the runtime crypto API modules for AES, SM4, and GHASH on arm64.

## Risks
The main risk is divergence between Kconfig names, object composition, and source-level registration behavior. Composite objects are especially sensitive because omitting a core or glue file can still compile partially but break the module at link or runtime.

## Test/build signals
Expected signals are successful object generation for each enabled config and correct module names in the resulting build outputs.
