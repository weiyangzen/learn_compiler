# Research: sources/linux/drivers/dibs/dibs_main.c

## Purpose
Implements the DIBS class core. It manages global client registration, device registration, sysfs exposure, IRQ forwarding setup, and subsystem initialization including optional loopback bring-up.

## Important APIs/data structures
- Global client table: `static struct dibs_client *clients[MAX_DIBS_CLIENTS]`, `max_client`, `clients_lock`.
- Global device registry: `struct dibs_dev_list` holding a list and mutex.
- Exported APIs:
  - `dibs_register_client()`
  - `dibs_unregister_client()`
  - `dibs_dev_alloc()`
  - `dibs_dev_add()`
  - `dibs_dev_del()`
- Sysfs attributes: `gid` and `fabric_id`.
- Module lifecycle: `dibs_init()` / `dibs_exit()`.

## Control flow
Client registration acquires the device-list and client locks, allocates a client ID slot, then iterates all already-known DIBS devices to invoke the client's `add_dev()` callback and install forwarding pointers in `dibs->subs[]`.

Client unregistration walks every registered DIBS device, verifies the client does not still own registered DMBs, disables forwarding, calls `del_dev()`, and finally frees the client slot. A busy client with active DMB registrations is rejected with `-EBUSY`.

Device allocation initializes a `struct device` shell tied to the `dibs` class. Device add allocates the per-device `dmb_clientid_arr`, registers the device with the core device model, creates the sysfs group, then notifies every registered client through `add_dev()` and forwarding setup before linking the device into the global list. Device deletion removes sysfs, clears forwarding, notifies all clients through `del_dev()`, unlinks the device, and drops the per-device client map.

Module initialization registers the `dibs` class and then delegates backend setup to `dibs_loopback_init()`. Module exit tears loopback down first and unregisters the class.

## Dependencies
- Public DIBS definitions from `<linux/dibs.h>`.
- Generic device model and sysfs APIs.
- Optional loopback backend via `dibs_loopback.h`.
- Standard kernel list, mutex, spinlock, and memory allocation primitives.

## Integration points
- Central bridge between DIBS clients and individual DIBS devices.
- Exposes DIBS devices under the `dibs` class with per-device `gid` and `fabric_id`.
- Relies on backend `struct dibs_dev_ops` implementations for `max_dmbs()` and `get_fabric_id()`.

## Risks
- `dibs_unregister_client()` inspects every DMB slot of every device, so large backends make unregister cost proportional to capacity.
- The `max_client` decrement logic only shrinks by one when the highest slot is freed; sparse client tables can persist.
- Client callbacks execute while the core is orchestrating registry state, so misbehaving clients can affect registration paths.

## Test/build signals
- Build signal: always part of `dibs.o` when `CONFIG_DIBS` is enabled.
- Runtime signal: DIBS devices should expose `gid` and `fabric_id` sysfs attributes.
- Test signal: if `CONFIG_DIBS_LO` is enabled, module init should also register the loopback device through the same path.
