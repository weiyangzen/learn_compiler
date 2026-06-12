# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/devlink.c

## Purpose
This file implements the Intel ice driver's main devlink integration for PF and SF instances. It exposes device information, firmware activation reload, driver reinitialization reload, devlink rate control for the Tx scheduler tree, runtime and driverinit parameters, and devlink regions for NVM, shadow RAM, and device capabilities.

## Important APIs/Data Structures
- `struct ice_info_ctx` is scratch state for devlink info reporting, including the formatted buffer, inactive firmware component versions, and discovered device capabilities.
- `ice_devlink_versions[]` maps devlink version keys to fixed, running, or stored getters, including PBA, management firmware, API/build versions, OROM, NVM, DDP package, netlist, and CGU versions.
- `ice_devlink_ops` is the PF devlink operations table. It wires reload, eswitch mode, info, flash update, rate node/leaf operations, and dynamic port creation.
- `ice_dvl_rdma_params`, `ice_dvl_msix_params`, and `ice_dvl_sched_params` define devlink parameters for RDMA protocol toggles, MSI-X vector limits, Tx scheduling layers, and local forwarding.
- `ice_nvm_region_ops`, `ice_sram_region_ops`, and `ice_devcaps_region_ops` define region snapshot/read callbacks.

## Control Flow
- `ice_allocate_pf()` allocates a devlink instance with `struct ice_pf` as private data and registers a devres cleanup action. `ice_allocate_sf()` creates nested devlink for subfunction private data.
- `ice_devlink_info_get()` waits for reset quiescence, discovers capabilities, reads inactive component versions when pending updates exist, reports serial number, then iterates `ice_devlink_versions[]` and publishes fixed/running/stored versions.
- Reload down handles either driver reinit or firmware activation. Driver reinit blocks unsafe states such as switchdev, ADQ, and VFs, then unloads/deinitializes. Firmware activation checks pending updates and triggers EMP reset.
- Reload up either rebuilds hardware/PF/VSI state and reloads the driver or waits for EMP reset completion.
- Devlink rate callbacks create, delete, parent, move, and configure scheduler nodes/leaves through scheduler APIs, after enabling custom Tx if ADQ/DCB are inactive.
- Parameter registration first registers RDMA and MSI-X groups, conditionally registers scheduler parameters, and seeds driverinit values from current PF state.
- Region callbacks allocate snapshot buffers, acquire/release NVM semaphores around chunked reads, and expose NVM, shadow RAM, or capability blobs.

## Dependencies
This file depends on the local driver core in `ice.h`, scheduler and VSI initialization helpers, firmware update helpers, DCB/ADQ state checks, eswitch mode helpers, subfunction support, and devlink kernel APIs. It uses AdminQ/NVM functions such as `ice_discover_dev_caps()`, `ice_get_inactive_*_ver()`, `ice_aq_nvm_update_empr()`, `ice_aq_read_nvm()`, `ice_write_one_nvm_block()`, `ice_read_flat_nvm()`, and `ice_aq_list_caps()`.

## Integration Points
The file is the PF-facing devlink entry point declared by `devlink.h`. It integrates with `port.c` through `ice_devlink_port_new()`, with firmware flashing through `ice_devlink_flash_update`, with eswitch configuration, with RDMA auxiliary device plug/unplug, and with scheduler topology exposed as devlink-rate nodes. `ice_pf` stores the devlink regions, PF devlink port, MSI-X limits, reset state, feature flags, and hardware state used here.

## Risks
- Devlink info and region reads depend on firmware/AdminQ availability and can fail during resets or NVM contention.
- Stored version fallback must keep pending and active versions aligned; missing pending data intentionally suppresses inactive values.
- Driver reload has a broad blast radius because it tears down hardware, VSI state, and netdev configuration.
- Rate tree changes are rejected when ADQ or DCB is active, but scheduler node lifetime and parent movement still rely on correct locking and devlink private data.
- NVM region reading is chunked to avoid semaphore timeout, but incorrect bounds or lock handling would expose firmware read failures or stale data.

## Test/Build Signals
Build coverage should compile this file with devlink, RDMA, eswitch, subfunction, flash update, NVM, and scheduler symbols available. Runtime signals include `devlink dev info`, `devlink dev reload` for driver reinit and firmware activation, `devlink region` snapshot/read of `nvm-flash`, `shadow-ram`, and `device-caps`, devlink param get/set for RDMA/MSI-X/scheduler parameters, and devlink-rate operations on scheduler nodes/leaves.
