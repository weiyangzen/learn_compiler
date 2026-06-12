# Research: sources/linux/drivers/crypto/inside-secure/Makefile

## Purpose
This Makefile fragment is the top-level Kbuild entry for Inside Secure crypto drivers in this subtree. It conditionally builds the Safexcel driver and always descends into the `eip93/` subdirectory.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SAFEXCEL) += crypto_safexcel.o` enables the Safexcel driver when configured.
- `crypto_safexcel-objs := safexcel.o safexcel_ring.o safexcel_cipher.o safexcel_hash.o` declares the object composition of the Safexcel build artifact.
- `obj-y += eip93/` makes the `eip93` directory part of the build unconditionally from this subtree’s perspective.

## Control Flow
- Build control is split: Safexcel is conditional on its config symbol, while `eip93/` is always traversed, leaving the actual inclusion of EIP93 objects to the subdirectory’s own Kconfig/Makefile logic.

## Dependencies
- Depends on the Safexcel source files and on the `eip93` subdirectory being present.
- Depends on higher-level Kconfig symbols such as `CONFIG_CRYPTO_DEV_SAFEXCEL` and whatever controls EIP93 inside the subdirectory.

## Integration Points
- Integrates this directory into the wider crypto driver build by exposing both Safexcel and EIP93 as child build targets.
- The unconditional `obj-y += eip93/` is the bridge that allows `inside-secure/eip93/Makefile` to decide whether any EIP93 objects are actually emitted.

## Risks
- Because `eip93/` is always traversed, stale or broken subdirectory build metadata can affect builds even when the final EIP93 config is disabled.
- Source file renames in the Safexcel implementation require synchronized updates here to avoid link failures.

## Test/Build Signals
- Build success is visible when Safexcel links when enabled and the `eip93` subdirectory is traversed without Kbuild errors.
- Broken object lists or missing files would surface immediately as compile or link failures.

