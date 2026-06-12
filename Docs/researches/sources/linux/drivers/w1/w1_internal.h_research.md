# Research: sources/linux/drivers/w1/w1_internal.h

## Purpose
`w1_internal.h` declares the private interfaces shared across the w1 core implementation files. It is not a public driver API; it coordinates master/slave lifecycle, search, family registration, global locks/lists, and the per-master async callback mechanism.

## Important APIs/data structures
- Slave flag bits: `W1_SLAVE_ACTIVE` and `W1_SLAVE_DETACH`.
- `struct w1_async_cmd`: list node plus callback for work executed by the per-master `w1_process` thread.
- Master attribute helpers: `w1_create_master_attributes()` and `w1_destroy_master_attributes()`.
- Search and attach helpers: `w1_search()`, `w1_search_devices()`, `w1_slave_found()`, `w1_attach_slave_device()`, `w1_slave_detach()`.
- Lookup helpers: `w1_search_slave()`, `w1_slave_search_device()`, `w1_search_master_id()`.
- Family helpers: `w1_family_registered()`, `__w1_family_get()`, `w1_family_put()`, `w1_reconnect_slaves()`.
- Global declarations: `w1_masters`, `w1_mlock`, `w1_flock`, max slave settings, master driver/device.

## Control flow
- This header has no executable flow.
- It defines how `w1.c`, `w1_family.c`, `w1_int.c`, and `w1_io.c` call into each other.
- Async commands inserted into a master `async_list` are later run by `w1_process_callbacks()`.

## Dependencies
- Public `<linux/w1.h>` for core w1 structures and constants.
- Kernel completion and mutex declarations.
- Implementations in the listed w1 core `.c` files.

## Integration points
- Provides private contracts between the core files in this work item.
- Separates public w1 APIs exported to drivers from internal lifecycle/search APIs.
- Family modules and master drivers should generally include public `<linux/w1.h>`, not this header.

## Risks
- Changing prototypes here has broad impact across the w1 core.
- Locking expectations are often documented only in implementation comments, so callers must preserve current context assumptions.
- `struct w1_async_cmd` callbacks must delete and free their list entry as documented; misuse can stall callback processing.

## Test/build signals
- Compile-time signal: all core w1 files include this header consistently.
- No runtime artifacts are created directly by this header.
- Symbol declarations should match exported implementations in `w1.c`, `w1_family.c`, `w1_int.c`, and `w1_io.c`.
