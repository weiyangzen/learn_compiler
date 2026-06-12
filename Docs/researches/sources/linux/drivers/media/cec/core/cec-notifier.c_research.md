# Research: sources/linux/drivers/media/cec/core/cec-notifier.c

## Purpose
This file implements the CEC notifier bridge between HDMI connector providers and CEC adapters. It shares physical address and connector metadata between components that may probe independently.

## Important APIs/Data Structures
The private `struct cec_notifier` stores a lock, list node, kref, HDMI device key, optional port name, connector info, CEC adapter pointer, and physical address. Exported APIs include `cec_notifier_conn_register`, `cec_notifier_conn_unregister`, `cec_notifier_cec_adap_register`, `cec_notifier_cec_adap_unregister`, `cec_notifier_set_phys_addr`, `cec_notifier_set_phys_addr_from_edid`, and `cec_notifier_parse_hdmi_phandle`.

## Control Flow
`cec_notifier_get_conn()` finds or creates a notifier keyed by HDMI device and optional port name. Connector registration resets state, stores connector info, and updates an already-bound adapter. Adapter registration binds the adapter to the notifier, copies connector info, and applies the physical address unless the adapter controls it itself. Physical address updates are stored and forwarded to the adapter. Unregister operations clear state and drop krefs.

## Dependencies
The implementation uses global lists, mutexes, krefs, device-tree phandle parsing, platform and I2C device lookup, EDID parsing, and CEC adapter APIs from `<media/cec.h>`/`<media/cec-notifier.h>`.

## Integration Points
HDMI/DRM or encoder drivers register connector state; CEC drivers register their adapters using the same HDMI device/port key. GPIO, I2C, and platform CEC drivers use the notifier to learn connector information and physical addresses without directly depending on the HDMI provider’s probe order.

## Risks
The HDMI `struct device *` is used as a lookup key after `put_device()`, so the contract assumes key identity remains meaningful and is not dereferenced. Mismatched port names prevent pairing. Incorrect reference balancing leaks notifiers or frees them while an adapter still expects updates. Device-tree parsing can return `-EPROBE_DEFER`, which probe paths must propagate correctly.

## Test/Build Signals
Signals include successful physical address propagation from EDID or connector state to CEC adapters, connector info appearing in `CEC_ADAP_G_CONNECTOR_INFO`, correct probe deferral when HDMI devices are not ready, and clean unregister with no stale notifier references.
