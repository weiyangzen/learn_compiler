# Research: sources/linux/drivers/crypto/nx/nx.c

## Purpose
This is the NX encryption driver’s core. It wraps the Power hypervisor `H_COP_OP` interface, builds NX-formatted scatterlists, parses device-tree capability properties, allocates per-transform contexts, and registers/unregisters all NX AES/SHA algorithms.

## Important APIs/Data Structures
- `nx_hcall_sync()`: synchronous hypervisor submission with busy retry and error/stat tracking.
- Scatterlist builders: `nx_build_sg_list()`, `nx_walk_and_build()`, `nx_build_sg_lists()`, `trim_sg_list()`.
- OF parsing helpers: `nx_of_update_status()`, `nx_of_update_sglen()`, `nx_of_update_msc()`, `nx_of_init()`.
- Registration helpers: `nx_register_skcipher()`, `nx_register_aead()`, `nx_register_shash()`, and `nx_register_algs()`.
- Context lifecycle: `nx_crypto_ctx_init()`, `nx_crypto_ctx_*_init()`, `nx_crypto_ctx_exit()`.
- Driver-global `struct nx_crypto_driver nx_driver`.

## Control Flow
- Module init registers a VIO driver; probe stores the device, reads OF properties, and calls `nx_register_algs()`.
- `nx_register_algs()` validates readiness, initializes stats/debugfs, and registers ECB/CBC/CTR/GCM/CCM/SHA/XCBC algorithms in sequence with unwind on failure.
- Each algorithm-specific file calls back into this core for context allocation and request scatterlist construction.
- `nx_crypto_ctx_init()` allocates aligned pages for the CSBCPB and input/output scatterlists, plus an extra CPB page for AEAD modes.
- Remove tears down debugfs and unregisters algorithms.

## Dependencies
- Power VIO hypervisor path (`vio_h_cop_sync`), OF properties, and the Linux crypto API.
- Structure/mode definitions from `nx.h` and `nx_csbcpb.h`.

## Integration Points
- Central integration point for all files under `drivers/crypto/nx/`.
- Exposes exported initialization helpers used by per-algorithm implementations.
- Bridges device-tree capability data into per-algorithm registration gating.

## Risks
- Algorithm registration depends on OF property parsing; malformed firmware data can silently suppress algorithms instead of hard-failing the driver.
- The remove path appears to unregister SHA256/SHA512 with swapped property-slot arguments, which is worth extra review as a potential cleanup bug.
- Scatterlist trimming and negative-length semantics are subtle and hypervisor-specific.

## Test/Build Signals
- Built into `nx-crypto.o` and initialized through `module_init(nx_init)`.
- Strong runtime signals are VIO probe success, debugfs creation when enabled, and successful sequential crypto registrations.
- Error counters in `nx_stats` help post-build validation of hcall failures.
