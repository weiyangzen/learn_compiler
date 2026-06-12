# Research: sources/linux/include/linux/net/intel/i40e_client.h

## Purpose
This header defines the legacy Intel i40e client interface used by auxiliary clients such as RDMA/iWARP. It describes LAN device information exported to clients, callbacks from LAN to client, and callbacks from client to LAN.

## Important APIs/Data Structures
- Version definitions and `struct i40e_client_version` describe the client interface version.
- `struct i40e_qv_info` and `struct i40e_qvlist_info` map queue vectors to MSI-X, CEQ/AEQ, and ITR indexes.
- `struct i40e_qos_params` and `struct i40e_params` carry priority/traffic-class QoS and MTU state.
- `struct i40e_info` exposes LAN MAC, netdev, PCI device, auxiliary device, MMIO address, function ID/type, PF-private pointer, qvector list, parameters, ops, MSI-X entries, ITR index, and firmware version.
- `struct i40e_ops` contains LAN-provided operations such as queue-vector setup, virtchnl send, reset request, and VSI context update.
- `struct i40e_client_ops` contains client-provided open/close, L2 parameter change, virtchnl receive, VF reset/enable, and VF capability callbacks.
- `struct i40e_client` and `struct i40e_client_instance` track registered clients and per-LAN instances.

## Control Flow
The LAN driver registers/unregisters client devices with `i40e_client_device_register()` and `i40e_client_device_unregister()`. When a LAN function is ready, the client `open()` callback receives `struct i40e_info`; when the netdev disappears or reset occurs, `close()` is called. Runtime changes flow through callbacks, while the client invokes `i40e_ops` to request LAN services.

## Dependencies
The header depends on `linux/auxiliary_bus.h` and references netdev, PCI, MSI-X, list, atomic, and MMIO types supplied by normal kernel include context.

## Integration Points
It integrates the i40e Ethernet driver with client drivers over the auxiliary bus and internal callback contracts. VF virtchnl paths and QoS/MTU change notification are explicit integration points.

## Risks
The interface version must change when structures or APIs change; mismatches can break client assumptions. Flexible-array `qv_info` allocation must match `num_vectors`. Reset and close callbacks must handle partially unavailable netdev/PF state.

## Test/Build Signals
Build signals include i40e and client driver compilation. Runtime signals include auxiliary device creation/removal, client open/close on probe/remove/reset, queue-vector setup, virtchnl message round trips, MTU/QoS notifications, VF reset/enable callbacks, and firmware-version reporting.
