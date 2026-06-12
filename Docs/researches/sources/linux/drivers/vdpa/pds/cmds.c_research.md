# Research: sources/linux/drivers/vdpa/pds/cmds.c

## Purpose
This file wraps PDS core admin queue commands used by the PDS vDPA device implementation. It translates vDPA lifecycle, status, MAC, queue-pair, and virtqueue operations into firmware commands.

## Important APIs/Data Structures
The exported functions are `pds_vdpa_init_hw`, `pds_vdpa_cmd_reset`, `pds_vdpa_cmd_set_status`, `pds_vdpa_cmd_set_mac`, `pds_vdpa_cmd_set_max_vq_pairs`, `pds_vdpa_cmd_init_vq`, and `pds_vdpa_cmd_reset_vq`. They construct `union pds_core_adminq_cmd` variants and collect `union pds_core_adminq_comp` completions. `struct pds_vdpa_vq_info` provides queue size, addresses, and indices.

## Control Flow
Each helper fills opcode, vDPA index, and VF id, then calls `pds_client_adminq_cmd`. Attribute helpers set the appropriate `PDS_VDPA_ATTR_*` field. VQ init sends queue length as `ilog2(q_len)`, descriptor/avail/used addresses, interrupt index, and wrapped avail/used indices. VQ reset asks firmware to stop a queue and then copies returned avail/used indices back into the local queue info after undoing packed-ring inversion.

## Dependencies
The file depends on PDS admin queue definitions, endian conversion helpers, virtio PCI modern context through the surrounding driver, and `vdpa_dev.h`/`aux_drv.h` for device state.

## Integration Points
`vdpa_dev.c` calls these functions during device add, reset, status transitions, feature-dependent queue setup, queue teardown, MAC provisioning, and queue-pair count changes. Firmware completion status is reported through device debug logs.

## Risks
Firmware command structure layout must match the PDS core interface. Queue length is encoded as `ilog2`, so non-power-of-two or unset lengths would be problematic. Packed-ring index inversion must stay synchronized with `vdpa_dev.c` state conversion. Admin queue failures generally prevent device add or mark queue/status operations as failed.

## Test/Build Signals
Build requires PDS core adminq headers. Runtime debug messages identify failed init, reset, status, MAC, queue-pair, VQ init, and VQ reset commands with firmware status and Linux error code.
