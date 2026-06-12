# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nic/main.c

## Purpose
This file registers the NFP core NIC application type and wires app-level lifecycle hooks for initialization, vNIC allocation/free, vNIC init/clean, and SR-IOV stubs.

## Important APIs/Data Structures
The main exported object is `const struct nfp_app_type app_nic`. Private callbacks include `nfp_nic_init()`, `nfp_nic_vnic_alloc()`, `nfp_nic_vnic_free()`, `nfp_nic_vnic_init()`, `nfp_nic_vnic_clean()`, and SR-IOV enable/disable stubs. It uses `struct nfp_app_nic_private` for per-vNIC app private data.

## Control Flow
App init checks that the physical ETH table count matches the expected number of data vNICs. VNIC allocation delegates to generic NIC allocation, then allocates app-private storage when non-empty. VNIC init/clean call DCB init/clean. Free releases app-private storage.

## Dependencies
It depends on NFP app, PF, netdev, NSP ETH table, CPP logging, and local NIC DCB declarations. The effective app-private size depends on `CONFIG_DCB`.

## Integration Points
This is the registration point by which the larger NFP app framework recognizes firmware app ID `NFP_APP_CORE_NIC`. It integrates NIC vNIC lifecycle with optional DCB support.

## Risks
If generic vNIC allocation succeeds but app-private allocation fails, callers must clean up generic allocation through the wider app framework. ETH table/vNIC count mismatch prevents app init, protecting later indexing assumptions.

## Test/Build Signals
Runtime signals include `ETH entries don't match vNICs` on mismatch. Successful NIC app binding should call vNIC allocation/init and install DCB only when supported and mapped.
