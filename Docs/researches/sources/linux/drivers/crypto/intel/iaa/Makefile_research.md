# Research: sources/linux/drivers/crypto/intel/iaa/Makefile

## Purpose
This Makefile defines how the Intel IAA crypto module is compiled, which source files are part of the core module, and how the driver inherits access to IDXD-private headers and namespace rules.

## Important APIs/data structures
- `ccflags-y += -I $(srctree)/drivers/dma/idxd -DDEFAULT_SYMBOL_NAMESPACE='"IDXD"'`
- `obj-$(CONFIG_CRYPTO_DEV_IAA_CRYPTO) := iaa_crypto.o`
- `iaa_crypto-y := iaa_crypto_main.o iaa_crypto_comp_fixed.o`
- `iaa_crypto-$(CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS) += iaa_crypto_stats.o`

These lines are the build contract for the module.

## Control flow
- When `CONFIG_CRYPTO_DEV_IAA_CRYPTO` is enabled, kbuild links `iaa_crypto.o` from `iaa_crypto_main.o` and `iaa_crypto_comp_fixed.o`.
- If the stats symbol is also enabled, `iaa_crypto_stats.o` is added to the same module.
- The extra include path and `DEFAULT_SYMBOL_NAMESPACE` setting ensure the driver can include IDXD internals and import/export symbols under the `IDXD` namespace.

## Dependencies
- kbuild module composition rules.
- The IDXD source tree at `drivers/dma/idxd`.
- The Kconfig symbols defined in the local Kconfig file.

## Integration points
- Couples the crypto driver to the IDXD subsystem at build time through private header access and symbol namespace alignment.
- Makes `iaa_crypto_comp_fixed.c` a required part of the module, which means fixed-Huffman mode is foundational rather than optional.

## Risks
- Including IDXD-private headers means the driver is tightly coupled to internal IDXD layout, not only a stable public interface.
- Namespace or include-path drift in the IDXD tree would break this build quickly.

## Test/build signals
- The file clearly shows the final module composition and the optional stats object.
- `DEFAULT_SYMBOL_NAMESPACE='"IDXD"'` is an important build signal that the module expects to resolve symbols from the IDXD namespace.
- There are no direct runtime tests here.
