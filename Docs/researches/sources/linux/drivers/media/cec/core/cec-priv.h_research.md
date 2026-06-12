# Research: sources/linux/drivers/media/cec/core/cec-priv.h

## Purpose
This private header shares internal CEC framework declarations between the core device-node layer, adapter state machine, and ioctl implementation.

## Important APIs/Data Structures
It defines `dprintk`, `call_op`, `call_void_op`, `to_cec_adapter`, and `msg_is_raw`. It declares `cec_debug`, monitor counter helpers, `cec_adap_status`, `cec_thread_func`, `cec_adap_enable`, internal physical/logical address setters, `cec_transmit_msg_fh`, `cec_queue_event_fh`, and the exported file operations object `cec_devnode_fops`.

## Control Flow
The macros centralize guarded driver-op invocation and debug printing. Function declarations allow `cec-core.c`, `cec-adap.c`, and `cec-api.c` to call each other without exposing these internals through public media headers.

## Dependencies
The header depends on `<linux/cec-funcs.h>` and `<media/cec-notifier.h>`, along with definitions of `struct cec_adapter`, `struct cec_fh`, `struct cec_msg`, `struct cec_event`, and `struct cec_devnode` from public CEC headers.

## Integration Points
`cec-core.c` uses `cec_devnode_fops`, `cec_thread_func`, and address cleanup helpers. `cec-api.c` uses transmit, address, monitor, and queue helpers. `cec-adap.c` uses debug and driver-op macros. Optional notifier cleanup uses the notifier header included here.

## Risks
`call_op` returns zero when an op is absent or the device is unregistered, which is convenient but can hide missing callback handling if used carelessly. Debug printing assumes an `adap` variable is in scope. This header is private; adding declarations here can increase coupling between core files.

## Test/Build Signals
Build signals are successful CEC core compilation across optional notifier, pin, and RC configurations. Runtime signals include debug parameter output through `dprintk` and safe no-op behavior when optional adapter callbacks are not present.
