# Research: sources/linux/include/linux/net/intel/libie/fwlog.h

## Purpose
This header defines the common Intel Ethernet firmware logging support interface. It describes log levels, per-module configuration, ring buffering, debugfs state, and optional exported helper functions.

## Important APIs/Data Structures
- `enum libie_fwlog_level` defines none, error, warning, normal, verbose, and invalid log levels.
- `struct libie_fwlog_module_entry` maps firmware module IDs to log levels.
- `struct libie_fwlog_cfg` stores module entries, options, registration state bits, and log resolution.
- `struct libie_fwlog_data` and `struct libie_fwlog_ring` model buffered firmware log data.
- `struct libie_fwlog` combines configuration, support state, ring, debugfs dentries, and an API group containing PCI device, AQ send callback, private pointer, and debugfs root.
- Public helpers are `libie_fwlog_init()`, `libie_fwlog_deinit()`, `libie_fwlog_reregister()`, and `libie_get_fwlog_data()` when `CONFIG_LIBIE_FWLOG` is enabled.

## Control Flow
Drivers populate the API group, set desired config options such as register-on-init, and call `libie_fwlog_init()`. When supported, firmware log events are configured and retrieved into a ring. Re-registration can restore firmware logging after resets. If the feature is disabled at build time, init returns `-EOPNOTSUPP` and other helpers are no-ops.

## Dependencies
The header depends on `linux/net/intel/libie/adminq.h` for AQ descriptors and firmware logging module IDs. It references PCI and debugfs types.

## Integration Points
It integrates Intel Ethernet drivers, Admin Queue command submission, firmware log ARQ events, and debugfs exposure of firmware log controls/data.

## Risks
Only one log level should be selected per module, with higher levels implying lower-severity inclusion. Ring indexes and sizes must be managed carefully to avoid overwriting unread data. Build-time stubs require callers to handle `-EOPNOTSUPP`.

## Test/Build Signals
Build coverage should include `CONFIG_LIBIE_FWLOG` enabled and disabled. Runtime signals include init/deinit, firmware support detection, module-level configuration through debugfs, registration after reset, ARQ log delivery, ring wraparound, and data extraction.
