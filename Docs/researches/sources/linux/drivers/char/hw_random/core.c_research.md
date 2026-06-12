# Research: sources/linux/drivers/char/hw_random/core.c

## Purpose
Provides the generic hardware RNG core: device registration, current-RNG selection, `/dev/hwrng`, sysfs controls, background entropy feeding into the kernel pool, and managed registration helpers.

## Important APIs/data structures
- Global selection state: `current_rng`, `cur_rng_set_by_user`, `rng_list`.
- Synchronization: `rng_mutex`, `reading_mutex`, RCU pointers, per-rng `kref`.
- Buffers/state: `rng_buffer`, `rng_fillbuf`, `data_avail`, `current_quality`, `default_quality`.
- Core APIs: `hwrng_register()`, `hwrng_unregister()`, `devm_hwrng_register()`, `hwrng_msleep()`, `hwrng_yield()`.
- User interfaces: `rng_dev_read()`, sysfs attrs `rng_current`, `rng_available`, `rng_selected`, `rng_quality`.
- Background feeder thread: `hwrng_fillfn()`.

## Control flow
- `hwrng_modinit()` allocates buffers and registers the `hw_random` misc device as `/dev/hwrng`.
- Driver registration appends to `rng_list`, normalizes quality, and may auto-promote the new backend to `current_rng` if it beats the previous quality and user space did not pin a selection.
- `set_current_rng()` initializes the chosen backend, swaps the RCU pointer, drops the old reference after grace period, and ensures the feeder kthread exists.
- `/dev/hwrng` reads either call `rng->read()` directly or use legacy `data_present`/`data_read`, caching bytes in `rng_buffer` under `reading_mutex`.
- `hwrng_fillfn()` continuously pulls from the current backend and credits entropy into the kernel pool using the backend quality estimate.
- Unregister removes the RNG from the list, wakes waiters through `dying`, and either switches to the best remaining RNG or drops the current one.

## Dependencies
- Miscdevice, sysfs, kthreads, workqueues, RCU, completion/kref management, and the kernel random subsystem.
- `struct hwrng` contract from `<linux/hw_random.h>`.

## Integration points
- All hardware-specific backends in `drivers/char/hw_random/` register through these APIs.
- User space interacts via `/dev/hwrng` and the device sysfs attributes.
- Entropy integration happens through `add_hwgenerator_randomness()`.

## Risks
- Complex lifetime management: RCU, krefs, cleanup work, and the feeder thread must stay aligned.
- Quality values influence auto-selection and entropy crediting, so bad backend estimates have system-wide effects.
- `/dev/hwrng` reads and feeder-thread reads share the same backend callbacks and locking.

## Test/build signals
- Build signal: `fs_initcall(hwrng_modinit)` ensures misc registration exists before use.
- Runtime signals include thread-creation failure and sysfs-visible current/available RNG state.
- Functional validation is registering/unregistering backends, reading `/dev/hwrng`, and seeing entropy feed continue after backend switches.
