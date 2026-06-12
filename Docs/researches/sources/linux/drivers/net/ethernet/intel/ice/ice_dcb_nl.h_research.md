# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb_nl.h

## Purpose

`ice_dcb_nl.h` declares the ICE DCB netlink setup and app synchronization hooks, with no-op stubs for non-DCB builds. It is the small interface between PF/VSI setup or DCB reconfiguration code and the DCBNL implementation in `ice_dcb_nl.c`.

## Important APIs and Data Structures

- `ice_dcbnl_setup(struct ice_vsi *vsi)` attaches DCBNL operations to a VSI netdev when DCB is supported.
- `ice_dcbnl_set_all(struct ice_vsi *vsi)` synchronizes current DCB app state to kernel DCB app tables and notifies userspace.
- `ice_dcbnl_flush_apps(struct ice_pf *pf, struct ice_dcbx_cfg *old_cfg, struct ice_dcbx_cfg *new_cfg)` removes app entries no longer present after a DCB config change.
- Under `!CONFIG_DCB`, all three functions are inline no-ops.

## Control Flow

The header selects real declarations or no-op stubs through `CONFIG_DCB`. Runtime control flow is implemented in `ice_dcb_nl.c`; callers can invoke these hooks without additional compile-time guards.

## Dependencies

- References `struct ice_vsi`, `struct ice_pf`, and `struct ice_dcbx_cfg`, all supplied by broader ICE headers included before or around this header.
- Depends on `CONFIG_DCB` to decide whether symbols are linked or inlined away.

## Integration Points

- PF/VSI netdev setup calls `ice_dcbnl_setup()`.
- DCB reconfiguration calls `ice_dcbnl_set_all()` to publish APP entries and `ice_dcbnl_flush_apps()` to remove stale entries.
- Non-DCB builds retain the same call sites through no-op stubs.

## Risks

- No-op stubs mean callers must not assume DCBNL state changes happened unless DCB is configured.
- The header does not include the definitions of referenced structs directly, relying on include order from ICE driver headers.
- Any signature change must stay synchronized with both implementation and stubs.

## Test and Build Signals

- Build with `CONFIG_DCB=y` validates external definitions from `ice_dcb_nl.c`.
- Build with `CONFIG_DCB=n` validates that call sites accept no-op behavior.
- Runtime signals are indirect through netdev `dcbnl_ops` registration and DCB app notifications.
