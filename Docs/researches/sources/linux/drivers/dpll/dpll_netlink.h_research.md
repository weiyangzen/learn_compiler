# Research: sources/linux/drivers/dpll/dpll_netlink.h

## Purpose
This header exposes notification helpers implemented in `dpll_netlink.c` so the rest of the DPLL framework can announce device and pin lifecycle events.

## Important APIs/Data Structures
The entire interface is four prototypes: `dpll_device_create_ntf()`, `dpll_device_delete_ntf()`, `dpll_pin_create_ntf()`, and `dpll_pin_delete_ntf()`. The corresponding change-notification functions are not declared here because they are exported differently from the implementation file.

## Control Flow
Callers create or destroy framework objects, then invoke these helpers. The implementation updates internal state-tracking and multicasts a generic-netlink event to the monitor group.

## Dependencies
The header assumes visible declarations for `struct dpll_device` and `struct dpll_pin` from surrounding framework headers. It is tightly coupled to `dpll_netlink.c`.

## Integration Points
Framework registration and teardown code include this header to trigger user-visible notifications without embedding netlink details into core lifecycle logic.

## Risks
The header is intentionally small, so the main risk is API drift if implementation behavior changes without keeping these declarations aligned. Missing forward declarations would also break inclusion in translation units that do not already know the object types.

## Test/Build Signals
The strongest signal is compile-time linkage: users of the notification helpers must resolve against `dpll_netlink.c`. At runtime, expected behavior is visible through emitted create/delete notifications to listeners.
