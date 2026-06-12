# Research: sources/linux/drivers/crypto/intel/ixp4xx/Kconfig

## Purpose
This Kconfig entry defines the build switch for the IXP4xx hardware crypto driver and declares the Crypto API features the driver provides or requires.

## Important APIs/Data Structures
- `config CRYPTO_DEV_IXP4XX` is a tristate option, so the driver can be built-in, modular, or omitted.
- Dependencies require `(ARCH_IXP4XX || COMPILE_TEST) && IXP4XX_QMGR && IXP4XX_NPE`, which reflects the driver's reliance on the IXP queue manager and network processing engine.
- `select` clauses pull in AES, DES, ECB/CBC/CTR modes, AEAD, authenc, and skcipher support from the Linux Crypto API.

## Control Flow
- If the symbol is enabled and dependencies are satisfied, Kbuild will compile `ixp4xx_crypto.o` as wired by the local `Makefile`.
- The selected Crypto API symbols ensure the algorithm families registered in `ixp4xx_crypto.c` have core support available.

## Dependencies
- Architecture or compile-test gate: `ARCH_IXP4XX || COMPILE_TEST`.
- Hardware/SoC infrastructure: `IXP4XX_QMGR` and `IXP4XX_NPE`.
- Crypto framework selections for symmetric ciphers and authenticated encryption.

## Integration Points
- This symbol is the top-level enablement for the entire `drivers/crypto/intel/ixp4xx` subdirectory.
- The `help` text names the underlying NPE engine, aligning the Kconfig entry with the probe logic in `ixp4xx_crypto.c`.

## Risks
- `select` forces a broad set of crypto primitives on, so configuration errors can be hidden until runtime if the underlying hardware blocks are absent or misdescribed.
- `COMPILE_TEST` broadens build coverage but can produce binaries on non-IXP systems that are not runnable without matching platform support.

## Test/Build Signals
- `make menuconfig` should expose the option only when queue-manager and NPE prerequisites are available or `COMPILE_TEST` is active.
- Enabling the symbol should compile the local object listed in `Makefile`.
- A module build should produce the IXP4xx crypto driver object with the registered skcipher and AEAD algorithms.
