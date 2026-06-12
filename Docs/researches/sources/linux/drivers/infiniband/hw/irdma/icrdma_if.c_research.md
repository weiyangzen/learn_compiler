# Research: sources/linux/drivers/infiniband/hw/irdma/icrdma_if.c

## Purpose
`icrdma_if.c` binds IRDMA to ice IIDC core auxiliary devices for generation 2 RDMA. It handles probe/remove, interrupt-vector allocation through ice, QoS/L2 event translation, traffic-class qset registration, reset requests, and common control/runtime initialization.

## Important APIs/Data Structures
- `icrdma_core_auxiliary_drv` exposes the auxiliary driver and IIDC event handler for `"ice.iwarp"` and `"ice.roce"`.
- `icrdma_probe()` allocates `struct irdma_device` and `struct irdma_pci_f`, initializes interrupts and hardware, then registers the IB device.
- `icrdma_iidc_event_handler()` handles MTU, TC-change, and critical-error events.
- `icrdma_lan_register_qset()` and `icrdma_lan_unregister_qset()` bridge IRDMA work-scheduler nodes to ice RDMA qsets.
- `icrdma_fill_device_info()` maps IIDC private device info into common RF/IW device fields.

## Control Flow
Probe allocates the verbs-facing device and RF state, fills gen2 PF attributes, allocates RDMA MSI-X qvectors with ice, calls `irdma_ctrl_init_hw()`, builds initial L2/QoS parameters, calls `irdma_rt_init_hw()`, registers the IB device, enables the VSI filter, stores driver data, and returns success. Error labels unwind in reverse order.

Events update runtime state: MTU changes call `irdma_change_l2params()`, before-TC-change suspends QPs and resets WS state, after-TC-change fills QoS parameters and resumes L2 settings, and critical OICR/HMC/PE errors mark reset and request an ice function reset.

## Dependencies
The file includes `main.h` and `<linux/net/intel/iidc_rdma_ice.h>`. It uses ice IIDC APIs for qset allocation, MSI-X qvectors, VSI filtering, and reset. Common IRDMA dependencies include control/runtime init, stats, work-scheduler, suspend/resume, and RDMA registration.

## Integration Points
`main.c` registers `icrdma_core_auxiliary_drv.adrv`. `hw.c` consumes `rf->gen_ops` callbacks for qset management and reset. `icrdma_hw.c` provides gen2 register and capability setup used during `irdma_ctrl_init_hw()`.

## Risks
Traffic-class changes are multi-step and depend on QP suspend completion; timeout or missed resume can disrupt active traffic. Interrupt allocation accepts partial vector allocation but requires at least `IRDMA_MIN_MSIX`. Probe/remove ordering must keep VSI filters, IB registration, control hardware, and qvectors balanced. Critical-error handling intentionally ignores the Q1 resource check code but resets for other PE/HMC/push errors.

## Test/Build Signals
Build signals include IIDC ice API compatibility. Runtime signals include successful iWARP and RoCE auxiliary probes, qvector allocation/freeing, MTU and TC event handling, qset add/delete calls, VSI filter toggling, and reset request behavior on critical events.
