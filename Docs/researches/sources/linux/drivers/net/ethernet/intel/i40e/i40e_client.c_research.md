# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_client.c

## Purpose

`i40e_client.c` connects the i40e LAN PF driver to auxiliary clients, especially the iWARP/RDMA client path. It owns the LAN device list, client instance lifecycle, auxiliary device registration, client open/close scheduling, VF message forwarding, VF/reset notifications, MSI-X vector exposure, queue-vector programming, and limited VSI context updates requested by clients.

## Important APIs and Data Structures

- Global state:
  - `LIST_HEAD(i40e_devices)` tracks registered LAN PF devices.
  - `DEFINE_MUTEX(i40e_device_mutex)` protects the LAN device list.
  - `DEFINE_IDA(i40e_client_ida)` allocates unique auxiliary-device ids.
- `i40e_lan_ops` exposes client callbacks implemented by this file: `virtchnl_send`, `setup_qvlist`, `request_reset`, and `update_vsi_ctxt`.
- `i40e_client_get_params()` fills `struct i40e_params` with per-user-priority traffic class and queue-set handles plus MTU.
- Notification APIs include `i40e_notify_client_of_vf_msg`, `i40e_notify_client_of_l2_param_changes`, `i40e_notify_client_of_netdev_close`, `i40e_notify_client_of_vf_reset`, and `i40e_notify_client_of_vf_enable`.
- Device lifecycle APIs include `i40e_lan_add_device`, `i40e_lan_del_device`, `i40e_client_device_register`, and `i40e_client_device_unregister`.
- Internal helpers manage auxiliary devices (`i40e_register_auxiliary_dev`, `i40e_auxiliary_dev_release`), client instances (`i40e_client_add_instance`, `i40e_client_del_instance`), MSI-X metadata, queue-vector state, and qvlist release.

## Control Flow

PF registration starts in `i40e_lan_add_device()`: under `i40e_device_mutex`, it rejects duplicate PFs, allocates an `i40e_device`, adds it to `i40e_devices`, creates a client instance, registers an auxiliary device named `iwarp`, sets the client service bit, and schedules service work. Instance creation builds `lan_info` from the main VSI, PF, PCI device, firmware versions, client ops, MTU, QoS handles, LAN MAC address, and iWARP MSI-X range.

Client binding occurs when an auxiliary client calls `i40e_client_device_register()`. The PF instance stores the client pointer, marks service requested, and schedules the service task. `i40e_client_subtask()` is the deferred opener: it exits if service was not requested, PF is down, or configuration is busy; otherwise, if the client is present and not already opened, it calls `client->ops->open`. After opening, it updates the PF VSI queue option `I40E_AQ_VSI_QUE_OPT_TCP_ENA` according to VSI down/up state.

Notifications are guarded consistently: each public notify function checks that `pf->cinst`, `client`, relevant `client->ops` callback, and `__I40E_CLIENT_INSTANCE_OPENED` are present before invoking client code. Close clears the opened bit and releases qvlist mappings.

Queue-vector setup allocates a flexible `qvlist_info` copy, validates that each vector index lies in the PF's iWARP MSI-X range, programs CEQ/AEQ interrupt registers, flushes writes, and stores the mapping for later release. Release resets PF interrupt linked-list entries and frees the stored qvlist.

Unregister deletes and uninitializes the auxiliary device, frees the client instance, removes the PF from the device list, and frees the list node. Client device unregister waits for service scheduling ownership, closes an opened client, releases qvlist state, clears the client pointer, and releases the service bit.

## Dependencies

- Includes kernel list, errno, auxiliary-device-adjacent client interfaces from `<linux/net/intel/i40e_client.h>`, and local `i40e.h`.
- Uses PF/VSI state bits such as `__I40E_CLIENT_SERVICE_REQUESTED`, `__I40E_DOWN`, `__I40E_CONFIG_BUSY`, `__I40E_VSI_DOWN`, and `__I40E_CLIENT_INSTANCE_OPENED`.
- Sends VF messages through `i40e_aq_send_msg_to_vf()` and updates VSI context through `i40e_aq_get_vsi_params()` and `i40e_aq_update_vsi_params()`.
- Programs hardware with `wr32`, `i40e_flush`, and i40e interrupt register macros.
- Uses kernel auxiliary bus primitives, IDA allocation, kfree/kzalloc helpers, bit operations, and sleeps.

## Integration Points

- Integrates the PF netdev lifecycle with RDMA/iWARP client lifecycle through `i40e_info` and `i40e_client` ops.
- Bridges VF-PF virtual channel messages for RDMA by wrapping `VIRTCHNL_OP_RDMA` in `i40e_client_virtchnl_send()`.
- Shares runtime L2 state with clients via `struct i40e_params`, including DCB-derived priority to TC mapping and queue-set handles from VSI info.
- Coordinates with the i40e service task: registration and client binding request service instead of calling open directly.
- Exposes MSI-X vectors by pointing clients at the PF's `msix_entries` beginning at `iwarp_base_vector`.

## Risks

- `i40e_lan_del_device()` dereferences `pf->cinst->lan_info.aux_dev` before checking `pf->cinst`; it assumes add-instance always succeeded before delete is called.
- `i40e_client_add_instance()` sets `pf->cinst = cdev` before auxiliary registration and then frees `cdev` on failure. The cleanup label clears `pf->cinst`, but callers must not observe the transient pointer concurrently.
- Queue-vector setup validates MSI-X vector range but assumes `v_idx - 1` is a valid linked-list register index; unexpected zero or malformed client data would be hazardous if not excluded by range values.
- Notification callbacks run into external client code while PF state can change; opened-state checks reduce but do not remove ordering risks around reset, unregister, and close.
- `i40e_client_update_vsi_ctxt()` only supports PF VSI TCP-enable changes and rejects VF updates, so clients requesting broader configuration receive errors or warnings.

## Test and Build Signals

- Build signals include exported symbols `i40e_client_device_register` and `i40e_client_device_unregister` resolving for the auxiliary client.
- Runtime registration should log LAN device add/delete messages and create/remove an `iwarp` auxiliary device.
- Client-open testing should verify service scheduling, callback ordering, and that failed `open` clears the opened bit.
- RDMA VF tests should cover `virtchnl_receive`, `virtchnl_send`, VF reset/enable callbacks, and error reporting from `i40e_aq_send_msg_to_vf`.
- Interrupt mapping tests should verify CEQ/AEQ register programming, release cleanup, and invalid vector rejection.
