# Research: sources/linux/drivers/crypto/intel/iaa/iaa_crypto_main.c

## Purpose
This is the core Intel IAA crypto compression driver. It binds the Linux async compression API to Intel IAA/IDXD workqueues, manages device and workqueue lifetime, maintains per-CPU workqueue selection tables, registers compression modes and the exported `deflate` algorithm, submits hardware descriptors for compression/decompression, performs optional post-compression verification, and exposes sysfs/debug hooks for driver behavior and statistics.

## Important APIs/data structures
- Global driver state:
  - `LIST_HEAD(iaa_devices)` and `DEFINE_MUTEX(iaa_devices_lock)`
  - booleans `iaa_crypto_enabled`, `iaa_crypto_registered`, `iaa_verify_compress`, `async_mode`, `use_irq`
  - topology counters `nr_iaa`, `nr_cpus`, `nr_nodes`, `nr_cpus_per_node`, `cpus_per_iaa`
  - per-CPU `wq_table`
- Workqueue balancing helpers:
  - `wq_table_next_wq()`, `wq_table_add()`, `alloc_wq_table()`, `free_wq_table()`, `rebalance_wq_table()`
- Compression-mode registry:
  - `add_iaa_compression_mode()`
  - `remove_iaa_compression_mode()`
  - `init_device_compression_modes()` / `remove_device_compression_modes()`
- Device/workqueue lifecycle:
  - `save_iaa_wq()`, `remove_iaa_wq()`
  - `iaa_wq_get()` / `iaa_wq_put()`
  - `iaa_crypto_probe()` / `iaa_crypto_remove()`
- Hardware execution helpers:
  - `check_completion()`
  - `iaa_compress()`
  - `iaa_decompress()`
  - `iaa_compress_verify()`
  - `iaa_desc_complete()`
  - `deflate_generic_decompress()` fallback
- Crypto API entry points:
  - `iaa_comp_acompress()`
  - `iaa_comp_adecompress()`
  - `iaa_comp_init_fixed()`
  - `iaa_acomp_fixed_deflate`
- Module entry/exit:
  - `iaa_crypto_init_module()`
  - `iaa_crypto_cleanup_module()`

## Control flow
- Module initialization computes CPU/node topology, registers the fixed compression mode through `iaa_aecs_init_fixed()`, registers an IDXD subdriver, creates `verify_compress` and `sync_mode` sysfs attributes, and initializes debugfs statistics if possible.
- When an IDXD workqueue probes through `iaa_crypto_probe()`, the driver verifies the device type and driver-name match, enables the workqueue, allocates the per-CPU workqueue table on the first device, saves the workqueue into `iaa_devices`, rebalances CPU-to-WQ assignment, and registers the `deflate-iaa` acomp algorithm when the first usable IAA device appears.
- Compression-mode registration is global. `add_iaa_compression_mode()` stores mode metadata before devices exist; later `init_device_compression_modes()` allocates per-device DMA-coherent AECS tables and runs mode-specific init callbacks.
- A compression request enters `iaa_comp_acompress()`: it checks driver enablement, picks a workqueue using the caller’s CPU, takes a safe workqueue reference, maps source and destination scatterlists, and calls `iaa_compress()`.
- `iaa_compress()` allocates an IDXD descriptor, binds the selected per-device compression mode AECS buffer, fills descriptor flags, and either submits asynchronously with callback state or waits synchronously for completion. If enabled, `iaa_compress_verify()` may immediately remap the buffers and run a hardware-assisted verify path that decompresses and compares CRCs.
- A decompression request enters `iaa_comp_adecompress()` and follows the same workqueue-selection and DMA-mapping pattern before calling `iaa_decompress()`. On some error cases, decompression falls back to `deflate-generic`.
- Asynchronous completions arrive in `iaa_desc_complete()`, which checks hardware status, updates stats, optionally falls back for decompression errors, optionally runs post-compression verification, completes the original crypto request, and frees the IDXD descriptor when requested.
- Removal through `iaa_crypto_remove()` quiesces the workqueue, removes it from the CPU balancing table, defers freeing until outstanding references drain, disables the hardware workqueue, rebalances, and when the last IAA device disappears it unregisters runtime availability by disabling the driver and freeing the per-CPU table.

## Dependencies
- Linux module, sysfs, NUMA, DMA, PCI, and scheduler facilities.
- Crypto async compression API from `<crypto/internal/acompress.h>`.
- IDXD internal headers and descriptor helpers from `"idxd.h"`.
- Shared driver declarations from `"iaa_crypto.h"` and optional stats hooks from `"iaa_crypto_stats.h"`.
- A software fallback decompressor via `crypto_acomp_decompress()` on a fallback request wrapper.

## Integration points
- Registers as an IDXD subdriver through `idxd_driver_register()` with `.probe`, `.remove`, and `.desc_complete` callbacks.
- Registers the Linux crypto acomp algorithm named `deflate` with driver name `deflate-iaa`, giving the compression framework a hardware-backed implementation.
- Exposes sysfs driver attributes `verify_compress` and `sync_mode`, making behavior tunable before hardware enablement.
- Imports the `IDXD` symbol namespace and depends on IDXD-private types/build wiring.
- Consumes compression modes provided by helper files such as `iaa_crypto_comp_fixed.c`.
- Emits optional debugfs/statistics integration through `iaa_crypto_debugfs_init()` and related update helpers.

## Risks
- The driver relies on single-entry DMA-mapped scatterlists for actual IAA submission; requests mapping to more than one SG segment are rejected, which can constrain callers unexpectedly.
- Workqueue lifetime is subtle because hot-remove must coordinate `ref` counts, `remove` flags, IDXD-private pointers, and delayed frees.
- Compression verification remaps buffers and launches an extra descriptor pass, which adds overhead and more failure modes beyond the primary compression operation.
- `set_iaa_sync_mode()` appears to map `"async"` to the same flag state as `"sync"` in the shown code, while `"async_irq"` sets both async and IRQ behavior; that makes mode semantics worth scrutinizing because the comments describe three distinct modes.
- Hardware timeouts explicitly disable the driver globally, so a bad device can collapse acceleration for all future requests until re-probe.
- The compression-mode registry is intentionally small and must be populated before devices probe; late mode registration returns `-EBUSY`.

## Test/build signals
- Build signals:
  - module registration through `module_init()` / `module_exit()`
  - exported acomp registration via `crypto_register_acomp(&iaa_acomp_fixed_deflate)`
  - sysfs attributes `verify_compress` and `sync_mode`
  - optional debugfs initialization and optional stats object wiring from the Makefile/Kconfig
- Runtime signals:
  - `pr_info("iaa_crypto now ENABLED")` and `pr_info("iaa_crypto now DISABLED")`
  - debug/error logs for descriptor allocation, DMA mapping, completion errors, verification mismatches, and fallback activation
  - `check_completion()` timeout handling, including global disable on suspected broken hardware
- There are no dedicated tests in this file; observable confidence comes from successful probe/registration, correct request completion, and sane behavior of fallback and verification paths under error conditions.
