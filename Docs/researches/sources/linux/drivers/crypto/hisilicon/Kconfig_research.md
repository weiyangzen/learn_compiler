# Research: sources/linux/drivers/crypto/hisilicon/Kconfig

## Purpose
Defines the build-time configuration menu for HiSilicon crypto accelerator drivers in this subtree. It declares which accelerators exist, what kernel features they depend on, and which crypto framework components they automatically select when enabled.

## Important APIs/Data Structures
- `config CRYPTO_DEV_HISI_SEC`: enables the original HiSilicon SEC block cipher accelerator.
- `config CRYPTO_DEV_HISI_SEC2`: enables the newer SEC2 accelerator with skcipher and AEAD support.
- `config CRYPTO_DEV_HISI_QM`: declares the shared queue-manager support used by multiple HiSilicon accelerators.
- `config CRYPTO_DEV_HISI_ZIP`: enables the ZIP compression accelerator.
- `config CRYPTO_DEV_HISI_HPRE`: enables the HPRE asymmetric accelerator for RSA, DH, and ECDH.
- `config CRYPTO_DEV_HISI_TRNG`: enables the HiSilicon TRNG driver.
- The key “data structures” here are Kconfig symbol relationships: `depends on`, `select`, and module naming conventions.

## Control Flow
Kconfig evaluates these entries during kernel configuration. Selecting a symbol causes its `depends on` constraints to gate visibility and build eligibility, while `select` lines automatically pull in required crypto framework or queue-manager pieces. For example, enabling `CRYPTO_DEV_HISI_HPRE` also selects `CRYPTO_DEV_HISI_QM`, `CRYPTO_DH`, `CRYPTO_RSA`, and `CRYPTO_ECDH`, which in turn makes the HPRE source files buildable through the directory Makefiles.

## Dependencies
- Architecture and platform gates such as `ARM64`, `64BIT`, `PCI_MSI`, `ACPI`, and `HAS_IOMEM`.
- Optional userspace accelerator integration through `UACCE || UACCE=n`.
- Crypto framework features like `CRYPTO_SKCIPHER`, `CRYPTO_AEAD`, `CRYPTO_RSA`, `CRYPTO_DH`, `CRYPTO_ECDH`, `CRYPTO_RNG`, and hash/auth helpers.

## Integration Points
- Drives the corresponding `obj-$(CONFIG_...)` rules in `sources/linux/drivers/crypto/hisilicon/Makefile` and `sources/linux/drivers/crypto/hisilicon/hpre/Makefile`.
- Encodes which common infrastructure must be present before subsystem code such as HPRE or SEC2 can compile or register algorithms.
- Serves as the user-facing configuration surface for module names like `hisi_hpre`, `hisi_sec2`, and `hisi_qm`.

## Risks
- `select` can force dependent symbols on even when their broader runtime assumptions are subtle, so mistakes here can create buildable but nonfunctional configurations.
- Architecture filters differ across blocks: some allow `COMPILE_TEST`, some require `ARM64`, and SEC2/ZIP/HPRE add `64BIT`; accidental edits can silently widen or narrow test coverage.
- If a source file grows a new dependency and this file is not updated, the failure will appear later at compile or link time rather than here.

## Test/Build Signals
- The primary signal is whether `make menuconfig`/`nconfig` exposes the symbols only under the right platform conditions.
- Build success for each selected symbol confirms that the `depends on` and `select` sets are sufficient.
- Module names documented in the help text (`hisi_sec`, `hisi_sec2`) provide an additional check that configuration and build outputs stay aligned.
