# Research: sources/linux/drivers/crypto/virtio/virtio_crypto_mgr.c

## Purpose
Maintains the global registry of active VirtIO crypto devices and supplies the device-selection logic used by algorithm contexts to bind themselves to a suitable accelerator.

## Important APIs/data structures
- Global `virtio_crypto_table`, `num_devices`, and `table_lock`.
- `virtcrypto_devmgr_add_dev()` / `virtcrypto_devmgr_rm_dev()`: lifecycle hooks for core probe/remove.
- `virtcrypto_dev_get()` / `virtcrypto_dev_put()`: combined device/module reference management.
- `virtcrypto_get_dev_node()`: choose the least-used started device on a NUMA node that supports the requested service/algorithm.
- `virtcrypto_dev_start()` / `virtcrypto_dev_stop()`: register/unregister skcipher and akcipher algorithms for a device.
- `virtcrypto_algo_is_supported()`: capability-bit validator.

## Control flow
Core probe adds a new device here before queue bring-up. Once a device reaches hardware-ready state, `virtcrypto_dev_start()` registers supported algorithm families. When a transform first receives a key, algorithm code calls `virtcrypto_get_dev_node()`, which scans the global list for a matching device, bumps its reference count, and returns it. On teardown or rekey failure, algorithm code drops that reference with `virtcrypto_dev_put()`. Remove/stop paths unregister algorithms and delete the device from the global table.

## Dependencies
- Linux list, mutex, module-refcount, and atomic APIs.
- Algorithm registration functions from the skcipher and akcipher implementation files.
- Capability layout from the VirtIO crypto UAPI.

## Integration points
- Central coordination layer between `virtio_crypto_core.c` and the algorithm files.
- Exposes selection policy based on NUMA node, service type, and algorithm bit.

## Risks
- Device count is capped at 32 with a simple global ID allocator.
- Selection policy is least-reference-count rather than load- or queue-aware, so it is only approximate balancing.
- If capability bits and algorithm numbers diverge from the UAPI contract, transforms may bind to an incompatible host accelerator.

## Test/build signals
- Runtime signal is visible algorithm registration/unregistration as devices start and stop.
- Build signal is successful linkage with core and algorithm files.
- No dedicated tests exist here; correctness is exercised indirectly through transform binding and module lifetime handling.
