# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ptype.c

## Purpose
Implements skbedit packet type handling for mlx5e TC offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_ptype`. Parsing only accepts `PACKET_HOST` and records `parse_state->ptype_host = true`.

## Control Flow
The parser validates the requested packet type. Non-host packet types return `-EOPNOTSUPP` with extack; host type updates parse state for later rule construction.

## Dependencies
Includes `act.h` and `en/tc_priv.h`. Depends on Linux packet type constants and the shared parse state.

## Integration Points
Registered in the NIC action table. Later parsing/offload code uses the `ptype_host` flag to shape receive behavior.

## Risks
Supporting only host type must remain explicit; accidentally accepting other packet types would imply semantics hardware does not implement here.

## Test/Build Signals
Build checks packet type constants. Runtime signals include skbedit ptype host offload and extack rejection for non-host ptype requests.
