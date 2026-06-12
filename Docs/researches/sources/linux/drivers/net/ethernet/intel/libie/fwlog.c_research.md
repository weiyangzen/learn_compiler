# Research: sources/linux/drivers/net/ethernet/intel/libie/fwlog.c

## Purpose
`libie/fwlog.c` implements Intel firmware logging support. It detects firmware log support, queries and sets firmware log configuration through admin queue commands, registers/unregisters for ARQ log events, exposes debugfs controls, stores incoming log data in a ring of buffers, and provides lifecycle/data APIs to drivers.

## Important APIs/Data Structures
- Exported APIs: `libie_fwlog_init()`, `libie_fwlog_deinit()`, `libie_get_fwlog_data()`, and `libie_fwlog_reregister()`.
- Admin queue helpers: `libie_aq_fwlog_set()`, `libie_aq_fwlog_register()`, and `libie_aq_fwlog_get()`.
- Ring helpers: `libie_fwlog_ring_empty()`, `libie_fwlog_ring_full()`, `libie_fwlog_ring_increment()`, `libie_fwlog_alloc_ring_buffs()`, `libie_fwlog_free_ring_buffs()`, `libie_fwlog_realloc_rings()`.
- Debugfs handlers cover module log levels, number of messages, enable state, log size, and data read/write reset.
- Key structures are `struct libie_fwlog`, `struct libie_fwlog_api`, `struct libie_fwlog_cfg`, `struct libie_fwlog_ring`, and admin queue descriptors/config responses.

## Control Flow
Initialization copies the driver-provided API, probes support by querying FW config, reads current config, allocates default ring descriptors and backing buffers, and creates debugfs files. Setting config builds a FW module array, fills an admin queue descriptor for `fw_logs_config`, applies ARQ/UART options, and calls the driver-provided `send_cmd`. Registration sends `fw_logs_register` and tracks `IS_REGISTERED`. Debugfs write paths parse user input, update cached config, optionally resize rings, and push config to firmware. Incoming ARQ log events call `libie_get_fwlog_data()`, which copies data into the tail slot and advances head on overflow. Deinit disables ARQ logging, removes debugfs/module state, unregisters, and frees ring memory.

## Dependencies
- Includes debugfs, seq/file helpers, random/vmalloc/allocation helpers, PCI device logging, and `<linux/net/intel/libie/fwlog.h>`.
- Depends on admin queue command definitions and a driver-provided `send_cmd` callback in `struct libie_fwlog_api`.
- Exports in namespace `LIBIE_FWLOG`.

## Integration Points
- Intel PF drivers call init/deinit during hardware lifecycle, call reregister after reset when necessary, and pass ARQ FW log event payloads into `libie_get_fwlog_data()`.
- Users interact through debugfs to enable modules, set levels, adjust ring size, and read collected data.
- Admin queue opcodes connect this library to firmware capabilities.

## Risks
- Ring size uses power-of-two wrapping; invalid sizes or failed reallocations must preserve existing buffers.
- Debugfs writes mutate firmware configuration at runtime and must validate module IDs, levels, enable values, and size indices.
- Deinit must disable and unregister logging to avoid firmware continuing to send events after driver teardown.
- `libie_get_fwlog_data()` assumes ring storage has been allocated; callers must only feed events after successful init/support detection.

## Test/Build Signals
- Build requires debugfs and admin queue header definitions and should export `LIBIE_FWLOG` symbols.
- Runtime signals include support detection query success/failure, debugfs directory/file creation, firmware config set/query/register command status, log data appearing in the ring, ring resize behavior, and clean deinit without lingering FW logging.
