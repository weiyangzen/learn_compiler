# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6.h

## Purpose
This header defines core IPU6 device identity, firmware names, hardware version helpers, platform-data structures, MMU hardware descriptors, and constants shared by the PCI root driver and auxiliary ISYS/PSYS drivers.

## Important APIs/Data Structures
`struct ipu6_device` is the PCI-root object containing PCI device, auxiliary devices, buttress state, firmware pointer/name, base MMIO, secure mode, hardware version, and probe readiness. `struct ipu6_mmu_hw`, `struct ipu6_hw_variants`, `struct ipu6_isys_internal_pdata`, `struct ipu6_isys_pdata`, `struct ipu6_psys_internal_pdata`, and `struct ipu6_psys_pdata` describe platform-specific hardware. Inline helpers classify IPU6, IPU6SE, IPU6EP, and IPU6EP_MTL.

## Control Flow
The PCI driver fills `struct ipu6_device`, mutates internal platform data according to `hw_ver`, and passes ISYS/PSYS pdata to auxiliary devices. MMU init consumes `struct ipu6_hw_variants`; ISYS consumes stream, SRAM, sensor-type, CSI-2, LTR, and memopen fields.

## Dependencies
The header depends on PCI, Linux list/types, firmware forward declarations, and `ipu6-buttress.h`.

## Integration Points
`ipu6.c`, `ipu6-isys.c`, `ipu6-isys-video.c`, and `ipu6-mmu.c` all use these definitions. It also declares `ipu6_fw_authenticate()` and `ipu6_configure_spc()` for firmware-related integration.

## Risks
Many constants must match firmware and silicon capabilities, including MMU stream/block counts, DMA address bits, SRAM sizes, and firmware file names. Hardware-version predicates drive substantial platform behavior, so new PCI IDs must be paired with correct version and pdata updates.

## Test/Build Signals
Compilation verifies that all IPU6 subdrivers share the same core contract. Runtime signals include correct firmware selection, matching MMU stream configuration, valid ISYS dimensions/queue limits, and successful SPC configuration during firmware open/authentication.
