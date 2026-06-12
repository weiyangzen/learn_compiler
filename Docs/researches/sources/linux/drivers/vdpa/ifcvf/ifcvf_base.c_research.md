# Research: sources/linux/drivers/vdpa/ifcvf/ifcvf_base.c

## Purpose
`ifcvf_base.c` provides low-level accessors for Intel IFC VF modern virtio PCI hardware. It discovers PCI vendor capabilities, maps common/notify/ISR/device/live-migration regions, reads and writes virtio configuration fields, configures queues, and resets interrupt callbacks.

## Important APIs/data structures
The key structure is `struct ifcvf_hw`, which stores MMIO capability pointers, notify metadata, vring array, feature state, live-migration config, and PCI device pointer. Important functions include `ifcvf_init_hw()`, `ifcvf_get_hw_features()`, `ifcvf_set_driver_features()`, `ifcvf_read_dev_config()`, `ifcvf_write_dev_config()`, `ifcvf_set_vq_address()`, `ifcvf_set_vq_ready()`, `ifcvf_get_vq_state()`, `ifcvf_set_vq_state()`, `ifcvf_stop()`, and `ifcvf_notify_queue()`.

## Control flow
Initialization walks the PCI capability list, selects vendor capabilities by `cfg_type`, validates BAR offsets and lengths through `get_cap_addr()`, stores capability pointers, reads queue count from common config, allocates one `vring_info` per queue, and computes notify addresses using `queue_notify_off` and `notify_off_multiplier`. Feature getters and setters select low/high feature pages through virtio common config registers. Queue operations select a queue, then read or write size, descriptor/avail/used addresses, ready state, MSI-X vector, or notify register. `ifcvf_stop()` synchronizes allocated IRQs, clears per-vring callbacks, and masks queue/config vectors.

## Dependencies
The file depends on modern virtio PCI register structures, PCI config-space access, MMIO accessor wrappers such as `vp_ioread*` and `vp_iowrite*`, Linux allocation, and live-migration state layout from `ifcvf_base.h`.

## Integration points
`ifcvf_main.c` calls these helpers from its `vdpa_config_ops` and PCI probe/remove paths. The live-migration state fields are used to expose vq avail indices through vDPA state operations. Notify physical addresses are returned by the main driver for direct notification mapping.

## Risks
Capability parsing must reject invalid BARs or lengths to avoid bad MMIO pointers. `ifcvf_get_driver_features()` writes to `device_feature_select` before reading `guest_feature`, which is easy to audit when comparing against virtio common config expectations. Queue state access assumes the live-migration BAR layout is present at BAR 4. Reset loops wait until device status becomes zero, so broken hardware can stall reset progress.

## Test/build signals
Build signals include successful compilation with modern virtio PCI headers. Runtime signals include complete capability discovery, nonzero `nr_vring`, valid notify addresses, accurate device config reads with stable generation, queue ready/address writes reflected in hardware, and queue notifications reaching notify MMIO.
