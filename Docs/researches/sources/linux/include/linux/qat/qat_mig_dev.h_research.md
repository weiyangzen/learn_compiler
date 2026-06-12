# Research: sources/linux/include/linux/qat/qat_mig_dev.h

## Purpose
Declares Intel QAT virtual-function migration device state and lifecycle APIs.

## Important APIs/Data Structures
`struct qat_mig_dev` stores parent accelerator pointer, migration state buffer, setup sizes, state size, and VF ID. APIs cover create, init, cleanup, reset, open/close, suspend/resume, save/load state, save/load setup, and destroy.

## Control Flow
Migration users create a device for a PCI VF, initialize it, open it for migration operations, suspend and save source state/setup or load destination setup/state, resume, close, clean up, and destroy.

## Dependencies
References `struct pci_dev` and uses fixed-width integer types.

## Integration Points
QAT accelerator VFIO or migration support code uses this interface to move VF state between hosts.

## Risks
State and setup sizes must match source and destination hardware/firmware versions. Lifecycle ordering is important to avoid leaking state buffers or resuming inconsistent VF state.

## Test/Build Signals
QAT migration builds, VF suspend/resume tests, save/load round trips, and incompatible setup-size error tests validate the contract.
