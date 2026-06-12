# Research: sources/linux/drivers/scsi/fcoe/libfcoe.h

## Purpose

`libfcoe.h` is a local debugging header for libfcoe implementation files. It declares the module-wide `libfcoe_debug_logging` bitmask and defines categorized conditional logging macros for general libfcoe, FIP, transport, and sysfs code.

## Important APIs/Data Structures

- `libfcoe_debug_logging` is the shared debug mask controlled by `fcoe_transport.c`.
- Logging bits are `LIBFCOE_LOGGING`, `LIBFCOE_FIP_LOGGING`, `LIBFCOE_TRANSPORT_LOGGING`, and `LIBFCOE_SYSFS_LOGGING`.
- `LIBFCOE_CHECK_LOGGING()` conditionally executes a command block when a bit is set.
- `LIBFCOE_DBG()`, `LIBFCOE_FIP_DBG()`, `LIBFCOE_TRANSPORT_DBG()`, and `LIBFCOE_SYSFS_DBG()` wrap `pr_info()` with subsystem-specific prefixes and context.

## Control Flow

The header has no independent runtime flow. Files such as `fcoe_ctlr.c`, `fcoe_sysfs.c`, and `fcoe_transport.c` include it and place debug calls in branch, error, and state-transition paths. When the relevant bit is enabled, the wrapped print statement runs; otherwise the macro compiles to a fast conditional no-op.

## Dependencies

The macros depend on kernel logging, `unlikely()`, and the shape of caller-provided objects: FIP logging expects a controller with `lp->host->host_no`, and sysfs logging expects a controller device with `id`.

## Integration Points

- Used by the libfcoe implementation files in this directory to share one debug mask and consistent log formatting.
- The mask is exposed as a module parameter by `fcoe_transport.c`.
- FIP logs integrate with controller/lport state, while sysfs logs integrate with controller device identity.

## Risks

- The macros evaluate fields in passed objects only when logging is enabled, so latent invalid pointer usage may appear only under debug logging.
- Since command blocks are passed as macro arguments, callers must avoid expressions with surprising side effects.
- Logging volume can become high in packet receive, timer, or discovery paths when debug bits are enabled.

## Test/Build Signals

- Build success confirms all logging call sites pass compatible object types.
- Runtime validation is enabling `debug_logging` bits and confirming categorized messages appear for transport actions, sysfs operations, and FIP state changes without crashing under debug-only pointer evaluation.
