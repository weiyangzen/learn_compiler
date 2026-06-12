# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/init.c

## Purpose
Initializes core ISHTP device state and starts the post-HBM bus flow by querying system-state subscribers.

## Important APIs/data structures
Exports `ishtp_device_init()` and `ishtp_start()`. Initializes `struct ishtp_device` lists, spinlocks, wait queues, host-client bitmap, HBM work item, and firmware-loader work item with `devm_work_autocancel()`.

## Control flow
`ishtp_device_init()` sets the device to initializing, clears FIFOs, initializes locks/lists, reserves host client ID 0 for HBM traffic, and wires work handlers. `ishtp_start()` waits for HBM startup via `ishtp_hbm_start_wait()` and then sends `ishtp_query_subscribers()`; failure disables the device and returns `-ENODEV`.

## Dependencies
Depends on Linux devm helpers, export support, scheduler primitives, `ishtp-dev.h`, `hbm.h`, `client.h`, and `loader.h`.

## Integration points
Called by low-level ISH device setup before HBM negotiation completes. The initialized work items are consumed by HBM receive paths and firmware-loader capability handling.

## Risks
If `devm_work_autocancel()` fails, the error is logged but initialization continues, which may leave firmware-loader capable devices unable to load host firmware. Startup assumes HBM state has already been advanced by lower layers.

## Test/build signals
Build checks exported init/start functions. Runtime signals include successful HBM wait, system-state query send, and no "link layer initialization failed" logs.
