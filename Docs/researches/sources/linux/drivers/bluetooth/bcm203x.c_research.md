# Research: sources/linux/drivers/bluetooth/bcm203x.c

## Purpose
`bcm203x.c` is a Broadcom Blutonium USB firmware loader for BCM2033 devices. Like `ath3k.c`, it primarily bootstraps hardware into an operational state and does not expose an HCI device directly.

## Important APIs/data structures
- `struct bcm203x_data`: probe-time state machine context with USB device pointer, firmware buffers, work item, URB, shutdown flag, and transfer progress counters.
- State constants:
  - `BCM203X_LOAD_MINIDRV`
  - `BCM203X_SELECT_MEMORY`
  - `BCM203X_CHECK_MEMORY`
  - `BCM203X_LOAD_FIRMWARE`
  - `BCM203X_CHECK_FIRMWARE`
  - `BCM203X_RESET`
  - `BCM203X_ERROR`
- Core routines:
  - `bcm203x_probe()`
  - `bcm203x_complete()`
  - `bcm203x_work()`
  - `bcm203x_disconnect()`

## Control flow
- Probe binds only to interface 0 and allocates a `bcm203x_data` context plus a reusable URB.
- It requests two firmware assets:
  - `"BCM2033-MD.hex"` for the mini-driver,
  - `"BCM2033-FW.bin"` for the main firmware image.
- Probe copies the mini-driver into a transfer buffer, copies the main firmware into a dedicated heap buffer, initializes a work item, stores interface data, and schedules the workqueue.
- `bcm203x_work()` submits the current URB after a small workqueue-delayed gap.
- `bcm203x_complete()` drives a multi-step state machine:
  - after mini-driver upload, it sends `"#"` to select memory,
  - waits for an interrupt response acknowledging memory selection,
  - streams the firmware in 4096-byte bulk chunks,
  - waits for a final interrupt response containing `"."` to confirm firmware load,
  - transitions to `BCM203X_RESET` on success.
- Disconnect sets a shutdown flag, cancels queued work, kills the URB, and frees buffers/URB ownership.

## Dependencies
- USB bulk and interrupt URB machinery.
- Firmware loader for the mini-driver and firmware images.
- Workqueue API to inject small delays between state-machine stages.
- Bluetooth logging helpers.

## Integration points
- Firmware assets must exist with the exact names `BCM2033-MD.hex` and `BCM2033-FW.bin`.
- The driver is selected by `CONFIG_BT_HCIBCM203X` and depends on `FW_LOADER`.
- This file represents a bootstrap stage for BCM2033 hardware before any higher-level Bluetooth transport can operate.

## Risks
- The state machine is protocol-fragile: it expects literal `'#'` and `'.'` acknowledgements and fixed endpoint addresses `0x81`/`0x02`.
- Error handling sets `BCM203X_ERROR` but does not always attempt recovery beyond stopping progress.
- Buffer sizing depends on the larger of mini-driver size and 4096; malformed firmware assets or unexpected protocol changes would surface as transfer failures.
- Completion and disconnect can race, mitigated only by the shutdown flag, work cancellation, and URB killing.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_HCIBCM203X`,
  - `MODULE_FIRMWARE()` declares both required firmware assets.
- Runtime signals:
  - BT error logs on missing firmware, URB submission failure, bad memory-select acknowledgement, or bad firmware completion marker.
  - Successful probe schedules firmware upload asynchronously rather than immediately exposing a usable HCI interface.
