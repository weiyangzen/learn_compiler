# Research: sources/linux/drivers/net/ethernet/amd/pds_core/auxbus.c

## Purpose
`auxbus.c` bridges `pds_core` to auxiliary bus clients. It registers and unregisters firmware clients, wraps client admin commands into core AdminQ commands, and creates or removes `struct pds_auxiliary_dev` instances for supported virtual interface types.

## Important APIs/Data Structures
Exported APIs are `pds_client_register()`, `pds_client_unregister()`, and `pds_client_adminq_cmd()`. Internal device lifecycle functions are `pdsc_auxbus_dev_register()`, `pdsc_auxbus_dev_add()`, `pdsc_auxbus_dev_del()`, and `pdsc_auxbus_dev_release()`. The file uses `struct pds_auxiliary_dev`, `struct auxiliary_device`, `struct pdsc`, `struct pdsc_viftype`, `union pds_core_adminq_cmd`, and `union pds_core_adminq_comp`.

## Control Flow
Client registration builds a `PDS_AQ_CMD_CLIENT_REG` AdminQ command with a device name and expects a nonzero client ID in the completion. Unregistration sends `PDS_AQ_CMD_CLIENT_UNREG`. Client command forwarding uses the VF's physical PF PCI device to recover the PF `pdsc`, wraps the client request inside `PDS_AQ_CMD_CLIENT_CMD`, copies only the requested payload length up to the wrapper capacity, and posts it to the PF AdminQ, optionally using fast polling.

Auxiliary-device creation starts in `pdsc_auxbus_dev_add()`. It validates the client function pointer and VIF type, locks the PF `config_lock`, rejects bad firmware/stopping states, checks firmware-advertised support plus driver support and devlink enablement, registers with firmware for a client ID, then initializes and adds an `auxiliary_device`. Deletion unregisters the firmware client, deletes/uninitializes the auxiliary device, clears the stored pointer, and runs under the same PF configuration lock.

## Dependencies
This file depends on `core.h` and `<linux/pds/pds_auxbus.h>`. It relies on `pdsc_adminq_post()` from `adminq.c`, VIF-type state initialized in `core.c`, PF/VF relationships from PCI SR-IOV helpers, and `config_lock` initialized in `main.c`.

## Integration Points
`main.c` calls `pdsc_auxbus_dev_add()` for the PF firmware-control client and for VFs during VF probe/reset, and calls `pdsc_auxbus_dev_del()` during remove/reset. `devlink.c` toggles VIF enablement by adding or deleting auxiliary devices for all known VFs. External auxiliary drivers consume the exported client registration and AdminQ forwarding API through `pds_auxiliary_dev`.

## Risks
The PF AdminQ is a shared resource, so client commands can fail when firmware is down, queues are unavailable, or reset/remove is in progress. Creation order is intentional: firmware registration happens before `auxiliary_device_add()` so client probe can issue AdminQ commands. If registration succeeds but auxiliary add fails, the rollback must unregister the client. The code treats unsupported VIF types as a non-error no-op, so callers must distinguish "not created" from hard failure by checking the output pointer.

## Test/Build Signals
Build signals are exported-symbol resolution for auxiliary clients and successful `pds_core.o` linking. Runtime signals include auxiliary devices appearing only for supported and enabled VIF types, client IDs being nonzero, clean firmware unregister during teardown, and client AdminQ commands returning direct firmware errno mappings.
