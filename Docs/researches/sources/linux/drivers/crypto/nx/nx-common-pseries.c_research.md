# Research: sources/linux/drivers/crypto/nx/nx-common-pseries.c

## Purpose
Implements the pSeries hypervisor-backed NX 842 compression driver. It issues `vio_h_cop_sync()` requests, tracks counters and latency histograms, reacts to OF property updates, and wires the generic 842 wrapper into a VIO `scomp` provider.

## Important APIs/Data Structures
- `struct nx842_devdata`: current live device pointer, hardware limits, and counter storage under RCU.
- `struct ibm_nx842_counters`: completion/failure/software-fallback counters and timing histograms.
- `nx842_build_scatterlist()`: converts buffers into pHyp scatterlists when they cross 4K boundaries.
- `nx842_validate_result()`: translates CSB completion codes into Linux error codes.
- `nx842_OF_upd*()` family: parse OF properties `status`, `ibm,max-sg-len`, and `ibm,max-sync-cop`.
- Sysfs/debug support: counter attributes and `nx_gzip_caps` group.
- `nx842_pseries_driver` / `nx842_pseries_alg`: backend contract and crypto registration.

## Control Flow
- `nx842_pseries_init()` verifies a compatible OF node exists, seeds global `devdata`, optionally queries hypervisor gzip capabilities, registers the VIO driver, and registers the pSeries VAS userspace API.
- `nx842_probe()` allocates fresh RCU-protected `devdata`, registers OF reconfiguration notifications, populates device limits through `nx842_OF_upd(NULL)`, registers the `scomp` algorithm, and creates sysfs groups.
- Compression/decompression validate alignment/size constraints, build direct or indirect DDEs, submit `vio_h_cop_sync()`, validate CSB results, and update success/failure statistics.
- `nx842_remove()` unregisters sysfs, crypto, and OF notifier state, then clears the RCU device pointer.

## Dependencies
- Shared 842 interface in `nx-842.h`.
- Power VIO and hypervisor interfaces.
- OF reconfiguration notifier and sysfs infrastructure.

## Integration Points
- Registers the same `842` / `842-nx` `scomp` algorithm names as the PowerNV backend.
- Exposes runtime metrics through per-device sysfs files and optional hypervisor capability sysfs entries.
- Uses `nx-842.c` for header/bounce-buffer behavior and software decompression fallback.

## Risks
- Global `devdata` is RCU-managed and reconfigured at runtime; lifetime bugs would be subtle.
- Driver behavior depends on OF properties remaining valid; malformed updates can disable the backend or shrink limits unexpectedly.
- Compression/decompression accept only hardware-aligned buffer regimes here; the generic wrapper must compensate correctly or callers get `-EINVAL`.

## Test/Build Signals
- Built as `nx-compress-pseries.o` when `CONFIG_CRYPTO_DEV_NX_COMPRESS_PSERIES` is enabled.
- Runtime signals include successful VIO probe, sysfs group creation, OF notifier registration, and `crypto_register_scomp()`.
- Counter and histogram sysfs files provide operational visibility for post-build validation.
