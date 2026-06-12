# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/pci.h

## Purpose
This NVKM core header defines the shared contract for PCI-backed NVKM device construction. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_device_pci`, `nvkm_device`, `pci_dev`.
- Functions/prototypes: `nvkm_device_pci_new`.
- Macros/constants: `__NVKM_DEVICE_PCI_H__`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/device.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; Linux platform/PCI/ACPI device APIs.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share PCI-backed NVKM device construction semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of PCI-backed NVKM device construction.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_device_pci_new` must match their implementations and device-selection tables. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
