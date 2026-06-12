# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_pp.h

## Purpose
This header declares enic port-profile operations and provides a helper macro for resolving the correct port-profile slot for self or VF targets.

## Important APIs/data structures
`ENIC_PP_BY_INDEX(enic, vf, pp, err)` maps `PORT_SELF_VF` to `enic->pp[0]` and other VF indexes to `enic->pp[vf]`, with bounds checking through `enic_is_valid_pp_vf`. Declared APIs are `enic_process_set_pp_request`, `enic_process_get_pp_request`, and `enic_is_valid_pp_vf`.

## Control flow
The macro performs validation and either assigns a profile pointer or jumps to `pp_err`. The functions declared here are implemented in `enic_pp.c` and drive the port-profile request state machine.

## Dependencies
It depends on `struct enic`, `struct enic_port_profile`, and `PORT_SELF_VF` definitions made visible through enic/vNIC headers included by users.

## Integration points
`enic_pp.c` uses the macro and implements the prototypes. `enic_main.c` uses these APIs from VF port netdev operations, and probe allocates the `enic->pp` array consumed by the macro.

## Risks
The macro contains a local label and expects the caller to have `vf`, `pp`, and `err` variables compatible with its expansion. It maps non-self VF `N` directly to `pp[N]`, so allocation sizing must match `num_vfs`. Misuse outside the established pattern can create confusing control flow.

## Test/build signals
Build signals are successful macro expansion in all `enic_pp.c` call sites and no type mismatch for declared APIs. Runtime signals are correct profile slot selection for self and each VF.
