# Research: sources/linux/drivers/crypto/chelsio/chcr_core.c

## Purpose
This file is the CHCR core transport and lifecycle layer. It registers the driver as a cxgb4 upper-layer driver, manages active/inactive Chelsio devices, forwards firmware responses to algorithm handlers, and starts or stops crypto algorithm registration when devices appear or disappear.

## Important APIs/Data Structures
- `struct chcr_driver_data drv_data`: global state holding active/inactive device lists, device count, driver mutex, and round-robin selection pointer.
- `struct cxgb4_uld_info chcr_uld_info`: cxgb4 ULD registration block tying add/state/rx callbacks into the network driver.
- `assign_chcr_device()`: round-robin selector used by algorithm transforms to bind to a hardware device.
- `chcr_uld_add()`: allocates and initializes `struct uld_ctx` when cxgb4 exposes a crypto-capable adapter.
- `chcr_uld_rx_handler()`: entry point for CPL responses from hardware; dispatches by opcode through `work_handlers`.
- `cpl_fw6_pld_handler()`: extracts the original crypto request cookie, decodes firmware status bits, and invokes `chcr_handle_resp()`.
- `chcr_uld_state_change()`: reacts to adapter state changes and triggers attach/detach plus `start_crypto()`/`stop_crypto()`.

## Control Flow
- Module init initializes global lists and mutexes, then registers the ULD via `cxgb4_register_uld()`.
- On ULD add, `chcr_uld_add()` verifies `ULP_CRYPTO_LOOKASIDE` support, allocates `uld_ctx`, and parks it on the inactive list.
- When cxgb4 reports `CXGB4_STATE_UP`, `chcr_dev_add()` moves the device to the active list and `start_crypto()` registers the algorithms.
- Crypto transforms later call `assign_chcr_device()` to pick one active device in round-robin order and cache it in their context.
- On firmware responses, `chcr_uld_rx_handler()` identifies the opcode and passes the payload to `cpl_fw6_pld_handler()`, which resolves the original `crypto_async_request` from the cookie and lets `chcr_algo.c` finish the request.
- On detach, `chcr_detach_device()` waits for inflight requests using delayed work and completion signaling, then removes the device from the active pool. If it was the last device, `stop_crypto()` unregisters the algorithms.
- Module exit unregisters the ULD, stops crypto registration, and frees all tracked device contexts.

## Dependencies
- Depends on `chcr_core.h` for context structures and declarations.
- Calls into `chcr_algo.c` through `start_crypto()`, `stop_crypto()`, and `chcr_handle_resp()`.
- Integrates tightly with cxgb4/Chelsio transport interfaces from `cxgb4_uld.h`, `t4_msg.h`, and adapter-private state.
- Uses Linux workqueues, completions, atomics, and list management for detach safety and global device bookkeeping.

## Integration Points
- Serves as the bridge between the network adapter driver and the Linux crypto-facing algorithm code.
- Exposes the device assignment interface used by all CHCR transforms.
- Owns the lifecycle boundary for when crypto algorithms become visible to the kernel.
- Updates adapter CHCR statistics on error and clears them during teardown.

## Risks
- The algorithm layer assumes `assign_chcr_device()` only returns valid, attached devices; races in active/inactive list handling would break request routing.
- Detach safety relies on inflight accounting from `chcr_algo.c`; mismatches could hang detach or free transport state while requests are active.
- Starting/stopping algorithm registration on device count transitions means a sequencing bug could leave algorithms registered without hardware backing.

## Test/Build Signals
- Build signal: compiles only in environments with cxgb4 ULD support and Chelsio transport headers available.
- Runtime signal: successful adapter attach should log the driver description and allow `start_crypto()` to register algorithms.
- Error signal: bad firmware cookies, unsupported opcodes, or lingering inflight requests emit explicit kernel log messages and increment adapter error stats.
