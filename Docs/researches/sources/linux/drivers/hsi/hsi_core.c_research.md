# Research: sources/linux/drivers/hsi/hsi_core.c

## Purpose
This file implements the HSI bus framework: controller/port/client device registration, client-driver matching, device-tree and board-info client instantiation, message allocation, async transfer dispatch, port claim/release, and port event notification.

## Important APIs/Data Structures
- `hsi_bus_type` defines the `hsi` bus, modalias attribute, uevent generation, and match logic using OF matching first and device/driver name matching second.
- Client lifecycle APIs include `hsi_new_client()`, `hsi_remove_client()`, `hsi_add_clients_from_dt()`, and `hsi_register_client_driver()`.
- Controller lifecycle APIs include `hsi_alloc_controller()`, `hsi_put_controller()`, `hsi_register_controller()`, and `hsi_unregister_controller()`.
- Transfer APIs include `hsi_alloc_msg()`, `hsi_free_msg()`, and `hsi_async()`.
- Port ownership/event APIs include `hsi_claim_port()`, `hsi_release_port()`, `hsi_register_port_event()`, `hsi_unregister_port_event()`, and `hsi_event()`.
- Device-tree parsing helpers translate string properties for mode, flow, and arbitration into HSI config constants and build channel arrays from `hsi-channel-ids` and optional `hsi-channel-names`.

## Control Flow
- `postcore_initcall(hsi_init)` registers the HSI bus.
- Controller drivers allocate controllers and ports with `hsi_alloc_controller()`, customize callbacks, then call `hsi_register_controller()`.
- Registering a controller adds the controller device, adds each port device below it, then scans static board info for matching clients.
- OF-capable port drivers call `hsi_add_clients_from_dt()`, which first registers an `hsi_char` client and then registers one HSI client per available child node after parsing channel and mode properties.
- Client drivers register through `hsi_register_client_driver()` and bind through OF match or device-name equality.
- Clients must claim a port before `hsi_async()`; async dispatch sets `msg->cl` and calls the port's controller-provided `async` callback.
- Controller/port removal unregisters child clients first, then ports/controllers.

## Dependencies
- Uses public HSI types and helpers from `linux/hsi/hsi.h`.
- Uses Linux driver core devices, bus registration, module ownership, kobject uevents, blocking notifiers, scatter-gather allocation, mutexes, and OF helpers.
- Uses the private board-info list declared in `hsi_core.h`.

## Integration Points
- OMAP SSI and other HSI controller drivers plug into the port callback table (`async`, `setup`, `flush`, `start_tx`, `stop_tx`, `release`).
- HSI client drivers such as `ssi_protocol.c` bind to devices created here and consume channel IDs by name.
- Static board files and device tree are both supported as client discovery sources.
- Port events are delivered through a blocking notifier chain to clients that registered after claiming the port.

## Risks
- `hsi_release_port()` calls the hardware `release` callback while holding the port mutex; callback implementations must avoid deadlocks against claim/release paths.
- `hsi_async()` warns if messages lack destructor or complete callbacks, but still dispatches; controller callbacks may later dereference missing callbacks.
- Device-tree parsing requires several properties; missing or malformed properties abort only that child client and log an error.
- `hsi_get_channel_id_by_name()` assumes channel names are non-null when comparing, so clients relying on names need valid `hsi-channel-names` or board-info channel names.
- Module reference management is tied to port claims; leaked claims pin the controller module.

## Test/Build Signals
- Bus registration happens at postcore init; missing bus registration prevents all HSI client-driver binding.
- Controller registration failures unwind already-added port devices.
- Runtime signals include `MODALIAS=hsi:<name>` uevents, HSI client devices under port devices, and successful async transfer callbacks from controller drivers.
