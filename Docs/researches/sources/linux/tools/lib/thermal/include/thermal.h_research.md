# Research: sources/linux/tools/lib/thermal/include/thermal.h

## Purpose
Public libthermal API header for thermal topology discovery, netlink commands, events, sampling, and data iteration.

## Important APIs/Data Structures
Defines callback operation structs `thermal_sampling_ops`, `thermal_events_ops`, and `thermal_ops`; data structs `thermal_trip`, `thermal_threshold`, `thermal_zone`, and `thermal_cdev`; `thermal_error_t`; callback typedefs; and all exported `LIBTHERMAL_API` functions.

## Control Flow
Header only; users initialize `thermal_ops`, call `thermal_init()`, use command/discovery helpers, optionally integrate event/sampling fds, and call `thermal_exit()`.

## Dependencies
Includes `linux/thermal.h` and `sys/types.h`; uses `THERMAL_NAME_LENGTH` from UAPI.

## Integration Points
Installed as the library-facing header for applications linking libthermal.

## Risks
Returned arrays are sentinel-terminated and allocation ownership is not documented in this header. Callback pointers are optional in practice but handler code assumes non-NULL only when enabled. ABI depends on struct layout and visibility attributes.

## Test/Build Signals
Compile a C consumer with this header, initialize no-op callbacks, discover zones, iterate arrays, and subscribe to event/sampling fds where kernel support exists.
