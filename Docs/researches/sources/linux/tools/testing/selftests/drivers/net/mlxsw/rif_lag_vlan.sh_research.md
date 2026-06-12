# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_lag_vlan.sh

## Purpose
VLAN-subinterface variant of the LAG RIF lifecycle test, checking two RIFs on `lag1.100` and `lag1.200`.

## Important APIs and Data Structures
Setup creates `lag1`, `lag2`, enslaves ports, and creates VLAN uppers `lag1.100` and `lag1.200` with addrgen disabled. Tests mirror `rif_lag.sh` but expect two RIFs for VLAN addresses.

## Control Flow
`lag_rif_add` adds two addresses and expects +2 RIFs. Deslavement of the physical port expects -2. Re-enslavement expects +2. The address-on-port transition expects the two VLAN RIFs to drop and one physical port RIF to appear.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; uses `vlan_create`, teamd helpers, devlink resource occupancy, and IP address helpers.

## Integration Points
Covers mlxsw RIF accounting for LAG VLAN netdevices and transition to physical-port RIFs.

## Risks
All risks from `rif_lag.sh` apply, plus VLAN upper cleanup. Expected deltas depend on exactly two VLAN uppers and no link-local RIFs.

## Test/Build Signals
Pass is exact +2/-2/+2 and net -1 RIF occupancy behavior. Requires two interfaces and teamd.
