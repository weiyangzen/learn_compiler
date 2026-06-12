# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_crypto.c

## Purpose
`libipw_crypto.c` implements the crypto algorithm registry and per-device crypto lifetime management for `libipw`. It provides delayed deinitialization so active encrypt/decrypt operations can drain before algorithm private state is freed.

## Important APIs/Data Structures
The file defines `struct libipw_crypto_alg`, the global `libipw_crypto_algs` list, and `libipw_crypto_lock`. Exported APIs are `libipw_crypt_info_init()`, `libipw_crypt_info_free()`, `libipw_crypt_delayed_deinit()`, `libipw_register_crypto_ops()`, `libipw_unregister_crypto_ops()`, and `libipw_get_crypto_ops()`. It also registers a built-in `"NULL"` crypto algorithm through `libipw_crypto_init()` and removes it in `libipw_crypto_exit()`.

## Control Flow
Device setup calls `libipw_crypt_info_init()` to zero the crypto state, attach the caller-provided spinlock, initialize the delayed-deinit list, and set up the timer. Key replacement calls `libipw_crypt_delayed_deinit()`, which clears the caller's pointer, queues the old `libipw_crypt_data`, and arms a one-second timer. The timer calls `libipw_crypt_deinit_entries()` until queued entries have zero references. Device teardown quiesces the list, deletes the timer synchronously, force-frees delayed entries, then frees all configured key slots.

## Dependencies
This file depends on Linux lists, timers, atomics, spinlocks, module reference counting, allocation helpers, and `libipw.h`. Algorithm modules such as WEP, TKIP, and CCMP depend on the registration API here.

## Integration Points
`libipw_module.c` initializes and exits this registry before/after algorithm modules. `libipw_wx.c` looks up algorithms by name and queues old key contexts for delayed deinit. `libipw_tx.c` and `libipw_rx.c` increment `libipw_crypt_data.refcnt` around crypto operations, which is what makes the delayed free safe.

## Risks
The delayed-free model requires every encrypt/decrypt caller to manage `refcnt` correctly. `libipw_register_crypto_ops()` does not reject duplicate names, so lookup order may matter if duplicate algorithms are registered. `libipw_crypt_delayed_deinit()` drops an entry if `crypt_quiesced` is already set, relying on teardown ordering to prevent leaks or use-after-free. Registry access returns an ops pointer after dropping the spinlock, so module reference acquisition must be handled by the caller.

## Test/Build Signals
Build signals are successful compilation and symbol exports. Runtime signals include clean module load/unload, no `BUG_ON(!list_empty(&libipw_crypto_algs))` on exit, successful WEP/TKIP/CCMP registration, key replacement under traffic without use-after-free, and no stuck delayed-deinit timer messages.
