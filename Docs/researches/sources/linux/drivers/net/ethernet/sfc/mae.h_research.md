# Research: sources/linux/drivers/net/ethernet/sfc/mae.h

## Purpose
Declares the EF100 Match-Action Engine MCDI interface used by TC offload code, including m-port management, counter streaming, capability checks, action resources, encapsulation matches, conntrack table operations, action rules, and MAE lifecycle.

## Important APIs/data structures
- `struct mae_mport_desc` stores firmware m-port descriptions in an rhashtable and optionally embeds a devlink port.
- `struct efx_mae` owns the MAE state for a NIC, currently the NIC pointer and m-port rhashtable.
- `struct mae_caps` stores match-field counts, supported encapsulation types, action priorities, and per-field support arrays for action and outer rules.
- Function groups cover m-port allocation/lookup/enumeration, counter stream start/stop/credits, firmware table discovery, capability validation, counter/encap/pedit/action-set allocation, outer/action rule insertion/removal, conntrack insert/remove, and `efx_init_mae()`/`efx_fini_mae()`.

## Control flow
The header defines API boundaries rather than implementation flow. Typical MAE setup initializes `struct efx_mae`, enumerates m-ports, gets tables and capabilities, validates TC match masks against capabilities, allocates supporting resources, inserts rules, and frees resources in reverse order during teardown.

## Dependencies
- Includes devlink, SFC `net_driver.h`, TC offload definitions, and MCDI protocol constants.
- Uses rhashtable linkage and firmware constants from included headers.

## Integration points
- TC flower, tunnel, conntrack, and action offload code call these functions to translate kernel offload state into firmware MAE resources.
- EF100 NIC code owns MAE initialization/finalization and m-port discovery.
- Counter streaming integrates with RX queues and TC counter state.

## Risks
- The header contains two declarations named `efx_mae_lookup_mport` with different second-argument names/semantics (`selector` and `vf`) but the same C type signature. This compiles as a duplicate compatible declaration, but it is confusing API documentation and can mislead callers about whether lookup is by selector or VF index.
- Resource lifetime is multi-stage and firmware-backed; callers must free counters, encap metadata, MAC pedit entries, action sets/lists, and rules in a consistent order.
- Capability arrays are indexed by MAE field IDs; changes in firmware field numbering require matching header updates.

## Test/build signals
- Successful build verifies exported prototypes match `mae.c` definitions and TC users.
- Runtime signals include MCDI return codes, extack messages from capability checks, and resource IDs returned by firmware.
