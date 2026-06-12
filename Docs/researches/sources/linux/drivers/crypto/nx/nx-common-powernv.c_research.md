# Research: sources/linux/drivers/crypto/nx/nx-common-powernv.c

## Purpose
Provides the PowerNV backend for NX 842 compression. It discovers NX coprocessors from firmware/device tree, configures either legacy ICSWX or newer VAS submission paths, and exposes a `scomp` algorithm by wiring the generic `nx-842.c` wrapper to PowerNV execution routines.

## Important APIs/Data Structures
- `struct nx842_workmem`: aligned CRB/DDL workspace required by the hardware.
- `struct nx_coproc`: per-chip coprocessor metadata, including VAS windows and coprocessor type/instance.
- DDE helpers: `setup_direct_dde()`, `setup_indirect_dde()`, `setup_ddl()`.
- Submission backends: `nx842_exec_icswx()` and `nx842_exec_vas()`.
- Discovery/config helpers: `nx_powernv_probe_vas()`, `nx842_powernv_probe()`, `nx_open_percpu_txwins()`, `nx_delete_coprocs()`.
- `nx842_powernv_driver` and `nx842_powernv_alg`: backend contract plus crypto registration.

## Control Flow
- Module init validates alignment assumptions with `BUILD_BUG_ON`, then searches for Power9 VAS-capable NX nodes first. If found, it configures RX/TX VAS windows and uses `nx842_exec_vas`; otherwise it falls back to legacy Power8-style `icswx`.
- Compression/decompression wrappers call `nx842_powernv_exec()` with the correct function code. That helper configures the CRB, submits it via copy/paste or icswx, waits for the CSB, and returns the hardware-produced output length.
- The generic `nx842_crypto_compress()` / `decompress()` front-end from `nx-842.c` handles headers and bounce buffers; this file only implements hardware execution.

## Dependencies
- `nx-842.h` shared interface.
- Power-specific firmware and VAS APIs: `opal`, `icswx`, `vas`, device tree helpers.
- Linux crypto compression API via `struct scomp_alg`.

## Integration Points
- Registers `842` / `842-nx` crypto compression algorithm.
- Registers a VAS userspace API for NX GZIP on VAS-capable systems, while kernel compression itself remains 842-only.
- Supplies `nx842_crypto_alloc_ctx()` with `nx842_powernv_driver`.

## Risks
- Two execution backends increase maintenance burden; regressions can affect one platform generation only.
- VAS setup depends on device-tree properties and per-CPU TX windows; partial discovery failures can leave the backend unavailable.
- CSB polling and DDE construction are low-level and sensitive to alignment/count assumptions.

## Test/Build Signals
- Built as `nx-compress-powernv.o` when `CONFIG_CRYPTO_DEV_NX_COMPRESS_POWERNV` is enabled.
- Runtime signal is successful module init, backend discovery, `crypto_register_scomp()`, and clean teardown in `nx_compress_powernv_exit()`.
- `BUILD_BUG_ON` checks provide compile-time layout validation for work memory and buffer constraints.
