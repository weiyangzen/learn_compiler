# Research: sources/linux/drivers/ata/pata_parport/fit3.c
## Purpose
This backend supports newer Fidelity International Technology TD-3000-era adapters, which extend the older FIT hardware with 8-bit and EPP-capable transfers. It is the protocol module intended for most later FIT portable disks and optical devices.

## Important APIs/Data Structures
The file exports `struct pi_protocol fit3` with `fit3_write_regr()`, `fit3_read_regr()`, `fit3_read_block()`, `fit3_write_block()`, `fit3_connect()`, `fit3_disconnect()`, and `fit3_log_adapter()`. `pi->mode` selects among 4-bit, 8-bit, and EPP access strategies.

## Control Flow
On connection the driver snapshots the host port state, enters the adapter's command mode, and enables an extra path for EPP mode 2. Register accesses and block transfers then follow mode-specific sequences until disconnect restores the original parport state.

## Dependencies
The backend depends on `pata_parport.h` and the generic core registration helper. It does not provide protocol-specific probing, so mode validation still depends on the core's generic scan of possible transfer styles.

## Integration Points
The object is registered with `module_pata_parport_driver(fit3)` and advertises `max_mode = 3` with `epp_first = 2`. That metadata is what lets the `pata_parport` core determine when the backend needs a wider EPP-capable port layout.

## Risks
The transport logic is compact but opaque, and mode 2 uses a separate connection-time setup step that can be easy to miss when auditing behavior. There is also no backend-specific self-test, so subtle EPP path issues may only surface as data-transfer failures rather than cleaner probe rejection.

## Test/Build Signals
The main signal is the adapter log string showing whether the 4-bit, 8-bit, or EPP path was selected. Build and runtime wiring are otherwise conventional for a `pata_parport` protocol backend.
