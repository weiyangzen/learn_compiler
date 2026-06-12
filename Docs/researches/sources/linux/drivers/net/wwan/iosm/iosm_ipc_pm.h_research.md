# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_pm.h

## Purpose
This header defines IOSM PM doorbell macros, host/device PM state machines, PM condition bits, the `iosm_pm` state object, and exported PM APIs.

## Important APIs/Data Structures
`union ipc_pm_cond` tracks IRQ, host-sleep, and link activity. `enum ipc_mem_host_pm_state` and `enum ipc_mem_dev_pm_state` model host and device sleep transitions. `struct iosm_pm` stores PCIe/device references, host pending bit, completion, PM conditions, AP/CP state, last notification, and pending HPDA flag. APIs cover init/deinit, sleep notification, s2idle state, host sleep/active preparation, wait for active, HPDA signaling, and PM trigger updates.

## Control Flow
Protocol code uses this header to transition into host sleep, wake, react to CP sleep notifications, and gate HPDA doorbells on PM state.

## Dependencies
It relies on `ipc_doorbell_fire` and doorbell IRQ constants supplied through protocol/PCIe includes. Types such as completions and device pointers are supplied by including kernel headers.

## Integration Points
Used by protocol, PCIe suspend/resume, and any path that must signal CP sleep or HPDA updates.

## Risks
Doorbell macros mask HPDA identifiers to one byte and encode fixed IRQ indices. Adding PM states requires careful synchronization with CP firmware and protocol handling.

## Test/Build Signals
Build signals catch enum/API mismatches. Runtime signals are correct host/device PM transitions, no unexpected PM state errors, and HPDA doorbells firing after wake when pending.
