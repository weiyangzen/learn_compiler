# Research: sources/linux/drivers/crypto/intel/Makefile

## Purpose
This Makefile is the Intel crypto-driver build aggregator. It decides which Intel crypto subdirectories are always built and which are gated by configuration symbols.

## Important APIs/data structures
- `obj-y += keembay/`
- `obj-y += ixp4xx/`
- `obj-$(CONFIG_CRYPTO_DEV_QAT) += qat/`
- `obj-$(CONFIG_CRYPTO_DEV_IAA_CRYPTO) += iaa/`

These are standard kbuild object-directory assignments rather than code APIs.

## Control flow
- During kbuild evaluation, Keem Bay and IXP4xx subdirectories are always descended into.
- QAT is built only when `CONFIG_CRYPTO_DEV_QAT` is enabled.
- The Intel IAA crypto subtree is built only when `CONFIG_CRYPTO_DEV_IAA_CRYPTO` is enabled.

## Dependencies
- Linux kbuild object-directory semantics.
- Configuration symbols resolved from the Kconfig layer.

## Integration points
- This is the build-system entry point that connects the Intel IAA crypto driver directory into the overall kernel build once its config symbol is selected.
- It also shows that IAA sits alongside other Intel crypto accelerators rather than being wired directly into the top-level crypto Makefile here.

## Risks
- The file is mechanically simple; the main risk is mismatching directory wiring with Kconfig symbol names.
- An incorrect gating symbol would cause silent omission from the build instead of a runtime failure.

## Test/build signals
- The explicit `obj-$(CONFIG_CRYPTO_DEV_IAA_CRYPTO) += iaa/` line is the main build signal for the IAA driver.
- There are no runtime or unit-test signals in this file.
