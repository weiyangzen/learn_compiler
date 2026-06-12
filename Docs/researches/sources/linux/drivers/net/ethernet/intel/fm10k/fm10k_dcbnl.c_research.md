# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_dcbnl.c

## Purpose
`fm10k_dcbnl.c` implements the optional DCB netlink operations for fm10k PF devices. It supports IEEE ETS priority-to-traffic-class mapping with strict priority only, PFC enable state tracking, and fixed host-managed IEEE DCBX mode.

## Important APIs and Data Structures
- ETS callbacks: `fm10k_dcbnl_ieee_getets()` and `fm10k_dcbnl_ieee_setets()`.
- PFC callbacks: `fm10k_dcbnl_ieee_getpfc()` and `fm10k_dcbnl_ieee_setpfc()`.
- DCBX callbacks: `fm10k_dcbnl_getdcbx()` and `fm10k_dcbnl_setdcbx()`.
- `fm10k_dcbnl_set_ops()` installs `fm10k_dcbnl_ops` on PF netdevices.
- Uses `struct ieee_ets`, `struct ieee_pfc`, `struct dcbnl_rtnl_ops`, and `struct fm10k_intfc`.

## Control Flow
Get ETS reports 8 traffic classes, no credit-based shaping, strict priority TSA, and priority mappings from the netdev. Set ETS validates that bandwidth shaping is zero and every traffic class uses strict priority, derives the needed traffic-class count from `prio_tc`, calls `fm10k_setup_tc()` if the number changes, then updates the netdev priority map.

Get PFC reports the max TC count and `interface->pfc_en`. Set PFC stores the new enable bitmap and, if the netdev is running, updates receive drop enable state. DCBX get/set only allow host-managed IEEE mode. `fm10k_dcbnl_set_ops()` limits DCBNL registration to PF MAC type.

## Dependencies
- Includes `fm10k.h` and depends on `CONFIG_DCB` through the Makefile and header stubs.
- Uses netdev TC mapping helpers, DCBNL structures/constants, `fm10k_setup_tc()`, and `fm10k_update_rx_drop_en()`.

## Integration Points
- Built only when `CONFIG_DCB` is enabled.
- Called during netdev setup through `fm10k_dcbnl_set_ops()`.
- Traffic-class changes integrate with queue mapping through `fm10k_setup_tc()`.
- PFC updates integrate with receive drop behavior through `fm10k_update_rx_drop_en()`.

## Risks
- The implementation intentionally rejects bandwidth shaping and non-strict TSA; user space expecting full ETS shaping receives `-EINVAL`.
- Priority map changes rely on `fm10k_setup_tc()` to rebuild queue layout correctly.
- DCBNL ops are PF-only; mistakenly installing on a VF would expose unsupported configuration.

## Test and Build Signals
- Build with `CONFIG_DCB=y` or module-enabled DCB validates object inclusion; build without it validates the inline stub in `fm10k.h`.
- Runtime signals include `dcbtool`/`lldptool` or netlink DCB operations reporting strict-priority ETS, rejecting unsupported modes, updating TC maps, and preserving PF-only registration.
