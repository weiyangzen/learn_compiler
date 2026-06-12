# Research: sources/linux/drivers/crypto/intel/iaa/iaa_crypto.h

## Purpose
This header defines the shared data model and constants for the Intel IAA crypto compression driver. It captures descriptor flags, hardware error/status constants, device/workqueue tracking structures, compression-mode abstractions, AECS table layout, and public function prototypes used across the IAA implementation files.

## Important APIs/data structures
- Operation flag macros for compression/decompression descriptor programming:
  - `IAA_DECOMP_*`
  - `IAA_COMP_*`
  - combined `IAA_COMP_FLAGS` and `IAA_DECOMP_FLAGS`
- Timeout and error definitions:
  - `IAA_COMPLETION_TIMEOUT`
  - `IAA_ANALYTICS_ERROR`
  - `IAA_ERROR_DECOMP_BUF_OVERFLOW`
  - `IAA_ERROR_COMP_BUF_OVERFLOW`
  - `IAA_ERROR_WATCHDOG_EXPIRED`
- `struct iaa_wq` models one usable IDXD workqueue plus refcounting/removal state and per-workqueue stats.
- `struct iaa_device_compression_mode` holds the per-device DMA-mapped AECS/Huffman table state for a named compression mode.
- `struct iaa_device` groups one IDXD device, its workqueues, its per-device compression modes, and per-device stats.
- `struct wq_table_entry` is the per-CPU round-robin lookup table used to pick a workqueue.
- `struct aecs_comp_table_record` defines the hardware AECS table layout containing CRC/checksum fields, output accumulator storage, literal/length symbols, and distance symbols.
- `struct iaa_compression_mode` defines a named global compression mode and the callbacks used to initialize/free device-specific instances.
- `struct iaa_compression_ctx` stores the per-transform runtime mode and behavioral flags for verification and async/IRQ execution.
- Exported declarations:
  - `iaa_aecs_init_fixed()`, `iaa_aecs_cleanup_fixed()`
  - `add_iaa_compression_mode()`, `remove_iaa_compression_mode()`
  - global `iaa_devices` and `iaa_devices_lock`

## Control flow
- This header does not execute logic itself, but it defines the objects passed through the probe, workqueue-selection, compression-mode initialization, and request-submission flows implemented in `iaa_crypto_main.c`.
- The `iaa_compression_mode` callback signatures formalize how mode-specific code such as `iaa_crypto_comp_fixed.c` plugs into the main driver.

## Dependencies
- Linux crypto core types from `<linux/crypto.h>`.
- IDXD kernel types from `<linux/idxd.h>` and `<uapi/linux/idxd.h>`.
- Common kernel list and atomic facilities indirectly required by the declared structs.

## Integration points
- Shared by the core driver and the fixed-mode helper implementation.
- Encodes the contract between mode providers and the core driver via `add_iaa_compression_mode()` and per-device mode initialization callbacks.
- Exposes global device tracking state that other IAA driver units can inspect under `iaa_devices_lock`.

## Risks
- The packed AECS table layout must stay consistent with hardware expectations; field-size or alignment mistakes would corrupt compression behavior.
- Refcount/removal state in `struct iaa_wq` is central to safe hot-remove handling; misuse by implementation code would cause leaks or use-after-free behavior.
- The low `IAA_COMP_MODES_MAX` value means mode-registration scalability is intentionally narrow and could become a constraint if more compression profiles are added.

## Test/build signals
- The header’s prototypes and structs make clear which symbols must be satisfied by the implementation files.
- Presence of stats fields and the workqueue/device structures signals that runtime introspection and balancing are first-class concerns.
- There are no direct tests here, but any build break in dependent source files would immediately expose contract mismatches.
