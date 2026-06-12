# Research: sources/linux/drivers/net/ethernet/sfc/sriov.h

## Purpose
This non-Siena `sriov.h` declares generic SFC SR-IOV netdev wrapper functions when `CONFIG_SFC_SRIOV` is enabled.

## Important APIs/data structures
- Declares wrappers for setting VF MAC, VLAN, spoof-check, link state, and retrieving `struct ifla_vf_info`.
- Uses `struct net_device` as the public entry object, keeping hardware-specific `struct efx_nic` details hidden from netdev ops callers.

## Control flow
There is no executable control flow in the header. Function bodies are in `sriov.c` and dispatch through NIC-type callbacks.

## Dependencies
It includes `net_driver.h` for driver and netdev-related type context and is guarded by `CONFIG_SFC_SRIOV`.

## Integration points
The header is consumed by netdev ops setup and other SFC driver files that need SR-IOV VF management declarations. It pairs directly with `sriov.c`.

## Risks
Consumers must respect the config guard; referencing these functions without `CONFIG_SFC_SRIOV` visibility causes build failures. The header shares the same guard macro name as the Siena-local `sriov.h`, so include paths must resolve the intended file.

## Test/build signals
Build signal is that `sriov.c` definitions match these prototypes and are compiled under the same config. Runtime behavior is observed through PF VF management operations.
