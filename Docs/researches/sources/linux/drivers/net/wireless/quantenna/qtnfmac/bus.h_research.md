# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/bus.h

## Purpose
This header defines the qtnfmac bus abstraction that separates common FullMAC logic from a concrete transport such as PCIe. It also defines firmware state, frame metadata, bus operation callbacks, shared bus state, locking helpers, and core attach/detach prototypes.

## Important APIs/Data Structures
`struct qtnf_frame_meta_info` contains magic bytes plus MAC/VIF IDs for host-buffer metadata. `enum qtnf_fw_state` tracks firmware lifecycle from detached through boot/active/running/dead. `struct qtnf_bus_ops` defines transport callbacks for preinit, stop, control TX, data TX, TX timeout, metadata mode, and RX start/stop. `struct qtnf_bus` owns device, firmware state, MAC array, QLINK transport, hardware info, NAPI, workqueues, bus lock, debugfs directory, netdev notifier, hardware ID, and aligned private storage.

## Control Flow
Inline wrappers dispatch common code operations to transport callbacks. Firmware-state helpers classify whether firmware is up or attached. `qtnf_bus_lock()` and `qtnf_bus_unlock()` serialize command/event processing through `bus_lock`.

## Dependencies
The header depends on netdevice and workqueue APIs plus local `trans.h` and `core.h`. It assumes transport implementations populate `bus_ops` and common core code initializes `struct qtnf_bus`.

## Integration Points
`cfg80211.c` includes this header for wakeup and bus/device context. Common qtnfmac core attach/detach functions operate on `struct qtnf_bus`, while PCIe transport code supplies callbacks and private data through `bus_priv`.

## Risks
Most wrappers do not NULL-check required callbacks, so transport initialization must be complete before common code invokes them. The bus private region is flexible-array storage; allocation sizing must account for transport-specific private state. Firmware state predicates influence cleanup and command gating, so state transitions must be consistent.

## Test/Build Signals
Build signals are successful common and PCIe compilation with shared headers. Runtime signals include successful core attach, control/data TX through transport callbacks, RX start/stop, TX timeout handling, and no command/event races under `bus_lock`.
