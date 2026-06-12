# Research: sources/linux/tools/testing/selftests/vfio/lib/drivers/dsa/dsa.c

## Purpose
Implements a libvfio driver for Intel DSA devices, providing reset/init, batch or single DMA memcpy, completion polling, software-error reporting, and MSI generation.

## Important APIs/Data Structures
Defines `struct dsa_state`, `dsa_ops`, probe/init/remove/memcpy/send_msi callbacks, descriptor initialization helpers, register caching, WQ/group configuration, `dsa_command`, and completion/error polling helpers.

## Control Flow
Probe matches Intel DSA PCI IDs and rejects devices needing interrupt-handle requests. Init enables PCI memory/bus mastering, resets device, caches BAR0 registers, configures work queue/group, enables device and WQ, enables MSI-X vector 1, and sets driver limits. Memcpy either submits one descriptor or batches descriptors through BAR2 portal, then waits for completion. Remove resets and disables MSI-X.

## Dependencies
Depends on libvfio PCI helpers, Linux idxd definitions, DSA register definitions in `registers.h`, MMIO read/write helpers, BAR0/BAR2 mappings, MSI-X support, and DMA-mapped driver state memory.

## Integration Points
Registered through `dsa_ops` and selected by `vfio_pci_driver_probe` on x86. VFIO tests use it as a hardware DMA engine for memory-copy and interrupt-generation scenarios.

## Risks
Programs real DSA hardware and assumes exclusive/isolated test ownership. Completion polling has no explicit timeout in the memcpy path. Register layout and opcode assumptions must match hardware generation. Software errors trigger hard test failure.

## Test/Build Signals
Builds into libvfio on x86. Runtime signal is successful driver initialization, DMA completion status `DSA_COMP_SUCCESS`, and generated MSI when requested.
