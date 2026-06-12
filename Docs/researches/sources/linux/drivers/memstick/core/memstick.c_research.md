# Research: sources/linux/drivers/memstick/core/memstick.c

## Purpose
This file implements the Sony MemoryStick core bus. It registers the MemoryStick bus and host class, manages host allocation/lifetime, detects cards asynchronously, reads card IDs, dispatches requests between card drivers and host drivers, and exports registration/request helper APIs.

## Important APIs and Data Structures
- `cmd_retries` is a module parameter controlling command retry count.
- Global state includes a freezable workqueue, an IDR for host IDs, and a spinlock protecting host ID allocation.
- `memstick_bus_type` defines bus matching, uevents, probe/remove, PM callbacks, and sysfs attributes for card type/category/class.
- `memstick_host_class` owns host device lifetime.
- Exported host APIs include `memstick_alloc_host()`, `memstick_add_host()`, `memstick_remove_host()`, `memstick_free_host()`, `memstick_suspend_host()`, and `memstick_resume_host()`.
- Exported request APIs include `memstick_next_req()`, `memstick_new_req()`, `memstick_init_req_sg()`, `memstick_init_req()`, and `memstick_set_rw_addr()`.
- Exported driver APIs include `memstick_register_driver()` and `memstick_unregister_driver()`.

## Control Flow
Module init creates a freezable workqueue, registers the MemoryStick bus, and registers the host class. Host drivers allocate a host, add it to get an ID/device, power it off, and schedule detection. Detection runs in `memstick_check()`: it takes runtime PM, locks the host, powers on if needed, stops an old card if present, allocates a temporary card, sets register read/write address, reads the card ID through request callbacks, compares it with an existing card if any, registers a new card device, and powers off if no card remains. Host request processing uses `memstick_next_req()` to retry failed requests and call the card's `next_request()` callback.

## Dependencies
- Includes `linux/memstick.h`, IDR, fs, delay, slab, module, and runtime PM APIs.
- Relies on host-driver callbacks such as `request()` and `set_param()`.
- Relies on MemoryStick protocol structures and TPC constants from public MemoryStick headers.

## Integration Points
- Host adapter drivers call the exported host APIs and use `memstick_detect_change()` to schedule media checks.
- Card protocol drivers register with `memstick_register_driver()` and match against type/category/class IDs.
- Uevents expose `MEMSTICK_TYPE`, `MEMSTICK_CATEGORY`, and `MEMSTICK_CLASS` for userspace matching.
- Block drivers use request initialization and completion behavior through the core request APIs.

## Risks
- Card detection depends on 500 ms completion timeouts; slow or faulty hardware may be treated as absent.
- `memstick_check()` coordinates device registration, old-card removal, runtime PM, and power changes under the host mutex; callback behavior must avoid deadlocks.
- Unsafe resume policy is configured elsewhere, but suspend/resume paths still depend on host/card state remaining coherent.
- Request retry behavior rewrites request errors and can hide transient host/card faults until retry exhaustion.

## Test and Build Signals
- Build signal is successful `memstick.o` compilation and exported-symbol resolution for host/block drivers.
- Runtime signals include bus/class registration, `memstickN` host devices, card sysfs attributes, uevents with ID fields, and successful block-driver probing after card detection.
- PM tests should cover host suspend/resume, media removal during suspend, and workqueue flushing during host removal.
