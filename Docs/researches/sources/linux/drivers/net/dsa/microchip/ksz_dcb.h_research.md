# Research: sources/linux/drivers/net/dsa/microchip/ksz_dcb.h

## Purpose
`ksz_dcb.h` declares the KSZ DCB helper API used by the common DSA driver. It exposes port priority, DSCP mapping, apptrust, and DCB initialization functions implemented in `ksz_dcb.c`.

## Important APIs/Data Structures
- `ksz_port_get_default_prio()` and `ksz_port_set_default_prio()` expose per-port default internal priority.
- `ksz_port_get_dscp_prio()`, `ksz_port_add_dscp_prio()`, and `ksz_port_del_dscp_prio()` expose the hardware DSCP-to-priority mapping table.
- `ksz_port_set_apptrust()` and `ksz_port_get_apptrust()` expose trusted priority sources such as PCP and DSCP.
- `ksz_dcb_init_port()` initializes per-port default DCB state.
- `ksz_dcb_init()` initializes switch-wide DCB state.

## Control Flow
`ksz_common.c` includes this header, installs the DCB functions in `ksz_switch_ops`, calls `ksz_dcb_init()` during switch setup, and calls `ksz_dcb_init_port()` during per-user-port setup. No state is defined in this header; all behavior is delegated to `ksz_dcb.c` and common `ksz_device` metadata.

## Dependencies
- Includes `<net/dsa.h>` for `struct dsa_switch`.
- Includes `ksz_common.h` for `struct ksz_device` and the shared driver model.

## Integration Points
- This is the compile-time contract between common DSA operations and `ksz_dcb.c`.
- Any DSA callback signature change must be reflected here and in `ksz_common.c`.

## Risks
- Because it includes `ksz_common.h`, include-order changes can create circular dependency issues if common declarations are expanded carelessly.
- Function prototypes must stay synchronized with `ksz_switch_ops`; stale prototypes will either fail builds or hide integration drift until link time.

## Test/Build Signals
- A successful build of the Microchip DSA driver validates all declarations against `ksz_dcb.c` definitions and `ksz_common.c` callback assignments.
- Runtime DCB behavior is tested through the implementation file, not through this header directly.
