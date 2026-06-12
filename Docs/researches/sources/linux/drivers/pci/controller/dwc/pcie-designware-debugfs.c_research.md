# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware-debugfs.c

## Purpose
This file adds debugfs support for generic DesignWare PCIe controllers. It exposes LTSSM status, optional RAS DES lane/error-injection/event-counter controls, and PTM debugfs operations backed by DesignWare/QCOM vendor-specific extended capabilities.

## Important APIs/Data Structures
`struct dwc_pcie_rasdes_info` stores the RAS DES capability offset and an event-register mutex. `struct dwc_pcie_rasdes_priv` is per-file private data containing the DWC pointer and table index. `err_inj_list[]` enumerates injectable errors. `event_list[]` enumerates event counters by group/event number. `dw_pcie_ptm_ops` supplies PTM debugfs callbacks.

Public entry points are `dwc_pcie_debugfs_init()` and `dwc_pcie_debugfs_deinit()`.

## Control Flow
`dwc_pcie_debugfs_init()` creates a top-level directory named from the device, allocates `debugfs_info`, initializes RAS DES debugfs when the capability exists, creates the LTSSM status file, stores mode, and creates PTM debugfs via `pcie_ptm_create_debugfs()`.

RAS DES init creates `rasdes_debug`, `rasdes_err_inj`, and `rasdes_event_counter` directories. Lane files select/read lane-detect and RX-valid bits. Error-injection writes parse user input based on error group, program the selected error type/count/value difference/VC, and trigger the injection. Counter files select an event under a mutex, read enable/status/lane/value fields, and program enable/lane fields.

PTM callbacks find the PTM VSEC, update responder/requester context bits, read context validity, and read 64-bit local/master/T1/T2/T3/T4 timestamps with stable-MSB loops. Visibility callbacks differ for RC and EP mode.

## Dependencies
The file depends on debugfs, DWC DBI helpers, RAS DES/PTM VSEC discovery helpers, seq_file, user-buffer parsing helpers, and the generic PCIe PTM debugfs framework.

## Integration Points
`dwc_pcie_debugfs_init()` is called from generic DWC host and endpoint setup after the controller is initialized. `dwc_pcie_debugfs_deinit()` is used during host deinit and endpoint cleanup. LTSSM text comes from `dw_pcie_ltssm_status_string()` and current state from `dw_pcie_get_ltssm()`.

## Risks
Debugfs writes can modify hardware error-injection and event-counter registers, so access is inherently diagnostic and potentially disruptive. RAS DES deinit unconditionally destroys the mutex through `pci->debugfs->rasdes_info`, so no-capability paths need careful handling. The source snapshot shows duplicate local declarations and an extra brace in the event-counter creation loop, which are build-risk signals.

## Test/Build Signals
Build with debugfs and PTM support. Runtime signals include top-level debugfs directory creation, graceful operation when no RAS DES capability exists, readable `ltssm_status`, successful PTM debugfs creation only when PTM VSEC exists, event-counter enable returning `-EOPNOTSUPP` for unsupported counters, and no crashes during deinit on devices without RAS DES.
