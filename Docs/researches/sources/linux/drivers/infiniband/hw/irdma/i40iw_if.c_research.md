# Research: sources/linux/drivers/infiniband/hw/irdma/i40iw_if.c

## Purpose
`i40iw_if.c` binds the IRDMA driver to the legacy i40e client interface for generation 1 iWARP devices. It translates i40e LAN callbacks into common IRDMA device setup, L2 parameter updates, reset requests, and close/remove behavior.

## Important APIs/Data Structures
- Static `struct i40e_client i40iw_client` and `i40e_ops` implement the i40e client contract.
- `i40iw_open()` allocates `struct irdma_device` and `struct irdma_pci_f`, initializes common hardware/runtime resources, and registers the RDMA device.
- `i40iw_close()` unregisters the RDMA device and marks reset state when requested.
- `i40iw_l2param_change()` updates MTU-related L2 parameters.
- `i40iw_auxiliary_drv` exposes the auxiliary driver for `"i40e.iwarp"`.

## Control Flow
Auxiliary probe obtains the i40e logical device and registers `i40iw_client`. i40e then calls `i40iw_open()`, which fills gen1 device information, calls `irdma_ctrl_init_hw()`, derives MTU and priority-to-TC/qset mappings, calls `irdma_rt_init_hw()`, and finally registers the IB device. Failure paths unwind runtime init, control init, allocated RF state, and the IB device.

Close gets the IB device by netdev, marks reset if needed, posts a port event, and unregisters the device. L2 parameter changes locate the RDMA device by netdev and call `irdma_change_l2params()` when MTU changes.

## Dependencies
The file includes `main.h`, `i40iw_hw.h`, and `<linux/net/intel/i40e_client.h>`. It depends on i40e client callbacks, RDMA core device lookup, common IRDMA control/runtime init APIs, and common IB registration helpers.

## Integration Points
`main.c` registers `i40iw_auxiliary_drv` at module init. `i40iw_fill_device_info()` sets gen1-specific fields consumed by `hw.c`, including hardware BAR address, MSI-X entries, PF id, protocol mode, limits selector, and reset operation.

## Risks
The open path assumes i40e supplies valid MSI-X entries, BAR address, netdev, and QoS data. Error unwinding must match initialization order to avoid leaked RF or IB device state. L2 update uses netdev lookup, so stale or missing IB device association causes updates to be ignored.

## Test/Build Signals
Build coverage checks i40e client API compatibility. Runtime signals include auxiliary probe/remove, i40e client open/close callbacks, gen1 hardware init success, iWARP-only registration, MTU changes updating VSI state, and reset requests reaching i40e.
