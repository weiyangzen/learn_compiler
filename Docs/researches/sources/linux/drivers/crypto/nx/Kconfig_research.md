# Research: sources/linux/drivers/crypto/nx/Kconfig

## Purpose
Defines the Kconfig surface for IBM NX crypto and compression drivers. It separates encryption support from 842 compression support and further splits compression by platform backend.

## Important APIs/Data Structures
- `config CRYPTO_DEV_NX_ENCRYPT`: enables Power pSeries encryption acceleration.
- `config CRYPTO_DEV_NX_COMPRESS`: enables generic 842 compression support through the crypto API.
- `config CRYPTO_DEV_NX_COMPRESS_PSERIES`: selects the pSeries VIO backend.
- `config CRYPTO_DEV_NX_COMPRESS_POWERNV`: selects the PowerNV backend.

## Control Flow
- Kconfig determines which object groups in `Makefile` are built and which module names appear.
- Encryption depends on `PPC_PSERIES && IBMVIO && !CPU_LITTLE_ENDIAN`, which reflects the hypervisor/VIO interface and endian assumptions in the driver.
- Compression support is layered: the generic `CRYPTO_DEV_NX_COMPRESS` option is the common logical feature, while platform-specific options supply the executable backend.

## Dependencies
- Selects `CRYPTO_AES`, `CRYPTO_CCM`, `CRYPTO_ALGAPI`, and `842_DECOMPRESS`.
- Compression platform backends depend on `PPC_VAS`.

## Integration Points
- The module names implied here match the build products in `Makefile`: `nx_crypto`, `nx_compress`, `nx_compress_pseries`, and `nx_compress_powernv`.
- These options gate whether the kernel exposes NX-backed crypto and compression algorithms to the crypto API.

## Risks
- Endianness and platform constraints are hard requirements; forcing these options outside the intended Power configurations would break runtime assumptions.
- Compression support is easy to misconfigure if the generic option is enabled without at least one platform backend.

## Test/Build Signals
- Primary build signal is whether the corresponding config symbol enables object lists in `sources/linux/drivers/crypto/nx/Makefile`.
- No runtime logic exists here; verification is successful Kconfig resolution and module/object creation.
