# Research: sources/linux/drivers/vdpa/ifcvf/ifcvf_base.h

## Purpose
`ifcvf_base.h` defines the shared constants, hardware state structures, adapter structures, and function prototypes for the Intel IFC VF vDPA driver.

## Important APIs/data structures
Constants identify supported N3000 PCI IDs, queue alignment, maximum PCI resources, live-migration BAR, minimum queue size, and MSI-X allocation modes. `struct vring_info` stores notify address, physical notify address, IRQ, callback, and MSI-X name. `struct ifcvf_lm_cfg` describes live-migration MMIO fields. `struct ifcvf_hw` is the core hardware state. `struct ifcvf_adapter` embeds the vDPA device, and `struct ifcvf_vdpa_mgmt_dev` embeds the management device plus shared hardware state.

## Control flow
This header has no runtime control flow, but its types shape the driver lifecycle. Probe fills `ifcvf_hw`; management-device add allocates an `ifcvf_adapter` referencing that hardware; vDPA ops call prototypes declared here to operate on virtio PCI state.

## Dependencies
The header includes PCI, vDPA, modern virtio PCI, virtio net/block/config, and uAPI vDPA definitions. It is included by both `ifcvf_base.c` and `ifcvf_main.c`.

## Integration points
The function prototypes are the contract between the low-level hardware implementation and the vDPA-facing main driver. The management and adapter structures define how PCI device lifetime, vDPA device lifetime, and shared `ifcvf_hw` state connect.

## Risks
Because `struct ifcvf_hw` owns both persistent management state and runtime callback/IRQ state, lifetime rules must keep the hardware object alive until all vDPA devices are unregistered. The live-migration register layout uses MMIO pointer arithmetic from the implementation, so structure field types and offsets must match hardware exactly.

## Test/build signals
Build signals include both IFCVF source files compiling against the same declarations. Static checking should catch prototype drift, missing includes, or field name mismatches. Runtime validation comes indirectly from successful probe, management registration, queue operations, and interrupt handling.
