# Research: sources/linux/drivers/vdpa/octeon_ep/octep_vdpa.h

## Purpose
`octep_vdpa.h` defines shared constants, hardware structures, queue state, vendor capability structures, and hardware helper prototypes for the Marvell Octeon EP vDPA driver.

## Important APIs/data structures
Constants define supported CN106K, CN105K, and CN103K PF/VF device IDs; mailbox and capability BAR indices; readiness signatures; mailbox register macros; and maximum callback interrupts. `enum octep_vdpa_dev_status` describes device initialization states. `struct octep_vring_info` stores callbacks and notify/callback addresses. `struct octep_pci_vndr_data` describes vendor capability data. `struct octep_hw` stores PCI device, BAR mappings, virtio common/device/ISR/notify pointers, queue array, config callback, negotiated features, queue count, config size, IRQ list, and virtio device ID.

## Control flow
This header has no executable control flow, but its status enum implies a lifecycle from allocation through BAR initialization, init, ready, and uninit. The prototypes define the expected hardware control path: status get/set/reset, queue select/notify/address/size/ready/state, device config reads, capability discovery, feature get/set, and feature verification.

## Dependencies
The header depends on PCI, vDPA, modern virtio PCI, and virtio net/block/crypto/config uAPI headers. It is intended to be included by the Octeon EP main and hardware source files named in the local Makefile.

## Integration points
`octep_vdpa_main.o` likely uses `struct octep_hw` and the declared helpers to implement vDPA operations, while `octep_vdpa_hw.o` likely implements MMIO, capability, feature, and queue access. Kconfig and the Makefile integrate this header into the module-only Octeon EP vDPA driver.

## Risks
The register macros combine base offsets with PF/VF index shifts, so incorrect indices or BAR mappings would produce invalid MMIO access. The hardware readiness signatures imply dependency on external Octeon emulation firmware/software being active before the driver is usable. Since only declarations are in this file, correctness depends on implementations preserving the struct layout and status lifecycle.

## Test/build signals
Build signals include `octep_vdpa_main.o` and `octep_vdpa_hw.o` compiling against these declarations. Runtime signals should include successful capability reads, ready-signature validation, queue notification setup, feature negotiation, IRQ registration, and status transitions to ready.
