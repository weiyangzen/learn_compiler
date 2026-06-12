# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/redirect_ingress.c

## Purpose
Implements redirect-to-ingress action handling for mlx5e TC offload, mainly for internal-port forwarding.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_redirect_ingress`. Validation checks redirect action/device conditions, and parsing uses internal port helpers to encode destination metadata in the flow action and eswitch destination slot.

## Control Flow
The action validates that the target can be represented as an ingress redirect. Parsing sets forwarding actions to an internal ingress port, resets interface counting as needed, and updates destination counts.

## Dependencies
Includes `act.h` and `en/tc_priv.h`. Depends on mlx5e internal port mapping and eswitch flow attributes.

## Integration Points
Complements `mirred.c` OVS/internal-port support by handling ingress redirection semantics. Registered in the FDB action table.

## Risks
Incorrect internal-port metadata would steer packets to the wrong software-facing port. Interface count resets affect duplicate-output detection in later actions.

## Test/Build Signals
Build requires internal-port helper symbols through TC private headers. Runtime signals include OVS redirect-to-ingress offloads and correct rejection when the target cannot be represented.
