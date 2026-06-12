# Research: sources/linux/drivers/reset/reset-scmi.c

## Purpose
Bridges the Linux reset-controller framework to ARM SCMI reset protocol domains exposed by a system controller.

## Important APIs/Data Structures
`struct scmi_reset_data` embeds `reset_controller_dev` and stores an SCMI protocol handle. A module-global `reset_ops` points at `struct scmi_reset_proto_ops`, whose assert, deassert, reset, and domain-count callbacks are used.

## Control Flow
SCMI probe validates the SCMI handle, obtains the reset protocol with `devm_protocol_get()`, allocates private data, sets `nr_resets` from `num_domains_get()`, and registers the reset controller. Runtime reset ops simply translate reset IDs into SCMI protocol calls.

## Dependencies
Depends on the SCMI bus, SCMI reset protocol, OF device nodes, module support, and reset-controller core.

## Integration Points
The SCMI device ID table binds protocol `SCMI_PROTOCOL_RESET` with name `reset`. Reset consumers use reset IDs defined by firmware for that SCMI reset domain set.

## Risks
The file uses a shared static `reset_ops`, so multiple SCMI reset instances would overwrite the pointer even though each stores its own protocol handle. Firmware domain numbering and availability are entirely external.

## Test/Build Signals
Build requires `linux/scmi_protocol.h`. Runtime signals include successful protocol acquisition, nonzero domain counts where expected, and SCMI firmware returning expected status for assert, deassert, and pulse reset.
