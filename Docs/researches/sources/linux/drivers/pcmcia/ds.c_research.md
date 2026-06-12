# Research: sources/linux/drivers/pcmcia/ds.c

## Purpose
This file implements the 16-bit PCMCIA driver-services bus. It registers PCMCIA client drivers, creates `pcmcia_device` instances from socket/CIS information, matches devices to static or dynamic IDs, handles fake-CIS firmware loading, exposes per-device sysfs attributes, and coordinates suspend/resume/remove behavior with the socket core.

## Important APIs/data structures
- Exported APIs include `pcmcia_register_driver()`, `pcmcia_unregister_driver()`, and `pcmcia_dev_present()`.
- `struct pcmcia_dynid` stores dynamic IDs added through the driver's `new_id` sysfs file.
- `pcmcia_bus_type` defines `.match`, `.uevent`, `.probe`, `.remove`, PM ops, and device attribute groups.
- `pcmcia_bus_callback` is registered with `cs.c` and supplies add/remove/requery/validate/suspend/early_resume/resume methods.
- Per-device state is held in `struct pcmcia_device`, including function number, device number, resources, IDs, config, and suspend/config flags.

## Control flow
Driver registration validates callbacks and product-string CRC hashes, initializes dynamic-ID storage, registers with the device core, and adds `new_id` when probe exists. When the socket core reports add, `pcmcia_bus_add()` marks the socket present, clears old CIS cache, and calls `pcmcia_card_add()`. Card add waits for resource setup, validates memory and CIS, handles anonymous memory cards when configured, determines multifunction count, and calls `pcmcia_device_add()` for each function. Device add allocates `pcmcia_device`, shares or creates `config_t` per function, sets resources, selects IRQ, queries CIS IDs, names the device, and registers it. Matching checks dynamic IDs first, then static IDs, including manufacturer/card/function/product hashes, pseudo-multifunction device numbers, user-approved FUNC_ID matching, fake CIS loading, and anonymous cards. Probe parses `CISTPL_CONFIG`, calls the driver probe, and re-queries pseudo multifunction cards if needed. Remove calls the client remove method and warns if resources were not released.

## Dependencies
The file depends on the PCMCIA core callback interface, CIS tuple helpers, resource helpers, firmware loader under `CONFIG_PCMCIA_LOAD_CIS`, CRC32 for modalias hashes, device core bus/class APIs, runtime/system PM, DMA mask initialization, and module reference counting.

## Integration points
It attaches to `pcmcia_socket_class` with a class interface, creates the socket `cis` sysfs file, registers callbacks into `cs.c`, and exposes the `pcmcia` bus for client drivers. It invokes `pcmcia_request_*` and `pcmcia_enable_device()` indirectly through client drivers, while enforcing cleanup warnings on remove.

## Risks
Device matching is intentionally conservative for FUNC_ID-only matches until userspace writes `allow_func_id_match`; changing this can bind generic drivers too eagerly. Fake CIS loading may require full re-enumeration if function count changes. Pseudo-multifunction handling can remove sibling devices when the primary device unbinds. `pcmcia_dev_present()` is documented as racy because physical presence can change immediately after the check.

## Test/build signals
Build into the `pcmcia` module and registers at `fs_initcall`, after `pcmcia_socket_class`. Runtime signals include `pcmcia` bus registration, `pcmcia:m...` modalias uevents, per-device sysfs attributes, dynamic `new_id` probing, firmware CIS override attempts when requested by ID tables, client driver probe/remove calls, and suspend/resume callbacks around socket PM.
