# Research: sources/linux/drivers/staging/media/ipu7/ipu7.c

## Purpose
This file is the PCI root driver for Intel IPU7/IPU7.5/IPU8 imaging hardware. It binds supported PCI IDs, maps BAR resources, loads CPD firmware, creates the ISYS and PSYS auxiliary bus devices, initializes buttress power/security state, configures per-generation MMU platform data, and handles system/runtime PM plus PCI FLR recovery.

## Important APIs/Data Structures
- Large static `ipu_isys_internal_pdata` and `ipu_psys_internal_pdata` instances describe IPU7, IPU7P5, and IPU8 MMU streams, ZLX pools, UAO plane mappings, CDC FIFO thresholds, and subsystem offsets.
- `ipu_buttress_ctrl` tables encode ISYS/PSYS power/frequency register controls for IPU7-family and IPU8-family parts.
- `ipu_internal_pdata_init()` fills common CSI-2 offset/stream-count/SPC details shared by all generated platform data objects.
- `ipu7_isys_init()` and `ipu7_psys_init()` allocate pdata, initialize IPU auxiliary bus devices, attach MMU instances, assign subsystem IDs, and add devices.
- `ipu7_dump_fw_error_log()` exports firmware error-log collection through the `INTEL_IPU7` namespace.
- `ipu7_pci_probe()`, `ipu7_pci_remove()`, PM callbacks, reset handlers, and `ipu7_pci_driver` are the driver-facing entry points.

## Control Flow
Probe enables the PCI device, maps BAR0 and BAR4, chooses firmware name/platform data/buttress controls from the PCI ID, initializes common platform-data fields, sets DMA mask and IRQ vectors, initializes buttress state, requests and validates firmware, creates ISYS and PSYS auxiliary devices, registers the shared interrupt, and then maps/authenticates firmware depending on secure mode. Non-secure mode allocates a fixed vmalloc firmware code region, copies ISYS/PSYS CPD images into it, initializes each subsystem MMU, maps the region through host DMA and IPU DMA, syncs it, and cleans MMU hardware state. Secure mode maps the signed CPD firmware through PSYS, authenticates it via buttress, then tears down temporary MMU state. Remove unmaps any firmware sg tables, frees non-secure firmware memory, cleans MMUs, deletes bus devices, disables runtime PM, exits buttress, and releases firmware. Suspend synchronizes IRQs; resume/runtime resume restore buttress and optionally rerun IPC reset/authentication.

## Dependencies
This file depends on PCI, firmware, DMA mapping, scatterlist, runtime PM, fwnode graph, Intel IPU bridge support, and IPU-local bus, buttress, CPD, DMA, MMU, and platform-register headers. It also relies on ABI types for firmware error logging and on CPD helpers to validate/copy firmware binaries.

## Integration Points
The PCI driver is the hardware root for downstream IPU auxiliary devices. ISYS depends on firmware-node graph or `ipu_bridge_init()` fallback before device creation. ISYS/PSYS children receive pdata with BAR-derived bases and per-subsystem MMU data. Buttress ISR callbacks handle shared interrupt work. Firmware mapping integrates host DMA, IPU DMA, and subsystem MMU setup so child firmware can execute. PM and PCI error callbacks coordinate with buttress state and authentication.

## Risks
The platform-data tables are dense hardware constants, so a single bad offset, stream count, or UAO/ZLX mapping can break only one generation or traffic class. `ipu7_pci_tbl` lists IPU7 and IPU7P5 IDs but not the IPU8 ID even though probe has an IPU8 case, which may intentionally be staged or may leave IPU8 unreachable. Firmware-region mapping uses vmalloc pages and manual sg table lifetime, making partial probe failures sensitive to cleanup ordering. Secure-mode error paths mix runtime-PM, MMU hardware init, mapping, and authentication, so unmatched puts or stale mappings are a risk. The recursive fwnode graph check follows `secondary` links and assumes that chain is sane.

## Test/Build Signals
Build coverage comes from compiling the `intel-ipu7` PCI driver with its local IPU dependencies and firmware ABI headers. Runtime signals include PCI probe logs for BAR mapping and firmware name, successful CPD validation, auxiliary ISYS/PSYS device registration, IRQ request success, firmware mapping/authentication logs, runtime PM resume behavior, and FLR prepare/done messages. Failure signals are `dev_err_probe()` paths for BAR mapping, firmware request/validation, bus-device init, MMU init, IRQ allocation, firmware mapping, and authentication.
