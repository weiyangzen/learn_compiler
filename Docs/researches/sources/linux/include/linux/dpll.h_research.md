# Research: sources/linux/include/linux/dpll.h

## Purpose
This header defines the kernel provider API for DPLL devices and pins, including netlink-exposed operations, registration, notification, and netdevice pin linkage.

## Important APIs/data structures
- `struct dpll_device_ops` contains callbacks for mode, supported modes, lock status, temperature, clock quality level, phase/frequency monitor state, and averaging factor.
- `struct dpll_pin_ops` contains callbacks for pin frequency, direction, state on DPLL or another pin, priority, phase offset/adjust, fractional frequency offset, measured frequency, embedded sync, and reference sync.
- `struct dpll_pin_frequency`, `struct dpll_pin_phase_adjust_range`, `struct dpll_pin_esync`, and `struct dpll_pin_properties` describe pin capabilities and labels.
- Registration APIs include `dpll_device_get()/put()/register()/unregister()`, `dpll_pin_get()/put()/register()/unregister()`, pin-on-pin registration, reference sync pairing, fwnode assignment, change notifications, and notifier registration.
- Netdevice helpers attach DPLL pin handles to netdevices when `CONFIG_DPLL` is enabled.

## Control flow
Drivers obtain DPLL and pin objects, register them with operation tables and private data, notify changes when hardware state changes, and unregister/put objects during teardown. Netlink handlers outside this header call provider callbacks to service user requests or dumps. In `!CONFIG_DPLL` builds, netdevice/fwnode helpers are stubs, while the core object declarations remain.

## Dependencies
The header depends on UAPI DPLL enums, device model, netlink extack, netdevice, notifier, rtnetlink, fwnode declarations, modules, and optional reference tracking through `CONFIG_DPLL_REFCNT_TRACKER`.

## Integration points
It integrates timing/synchronization hardware drivers with generic DPLL netlink userspace, network devices that expose timing pins, firmware node discovery, and kernel notifier chains.

## Risks
Callback implementations must validate hardware capability and return precise extack errors. Object reference tracking and unregister ordering are important because pins can be linked to devices, fwnodes, parent pins, and reference sync pairs. Frequency and phase range declarations must match hardware or userspace may request invalid settings.

## Test/build signals
Build coverage verifies provider callback signatures and config stubs. Runtime signals include successful netlink enumeration/configuration, correct notifications for device/pin changes, stable netdevice pin handles, and clean unregister without reference leaks.
