# Research: sources/linux/arch/s390/kvm/pci.h

## Purpose
This header defines the internal data structures and public entry points for s390 KVM PCI passthrough support, especially the state needed for interpreted adapter interruption forwarding.

## Important APIs/Data Structures
`struct kvm_zdev` associates a host `zpci_dev` with a `struct kvm`, cached FIB state, and a VM-local list entry. `struct zpci_gaite` models one guest-adapter interruption table entry. `struct zpci_aift` groups the global GAIT, summary-bit vector, lookup table, and locks protecting them. The exposed APIs cover AEN init/exit, VM-local device list init/clear, zPCI operations, and module init/exit. `kvm_s390_pci_si_to_kvm()` maps a summary-bit index back to a VM, and `kvm_s390_pci_interp_allowed()` centralizes the machine/capability gate for interpretation.

## Control Flow
This file does not execute logic beyond two inline helpers. `kvm_s390_pci_interp_allowed()` reads the machine ID and SCLP capability bits, rejecting interpretation on selected systems or when required firmware features are absent. The rest of the file is declarative and shapes the control flow implemented in `pci.c`.

## Dependencies
It depends on KVM core types, Linux PCI types, airq infrastructure, CPU ID retrieval, and SCLP feature state. The machine-ID filter bakes in hardware-specific exclusions where shared host memory support is unavailable.

## Integration Points
`pci.c` is the direct implementation consumer. Other s390 KVM code can use the prototypes and the summary-bit-to-VM helper. The capability gate affects whether module init allocates global forwarding state and whether VM/device registration enables interpreted zPCI.

## Risks
The primary risk is that structure layout or capability gating becomes inconsistent with host zPCI expectations. The hard-coded machine exclusions are maintenance-sensitive: if hardware support policy changes, stale checks here could incorrectly disable or enable interpretation.

## Test/Build Signals
Build coverage is straightforward because `pci.c` and any caller include this header. Runtime validation happens indirectly through successful zPCI guest registration, correct summary-bit routing, and the absence of interpretation on unsupported machines.
