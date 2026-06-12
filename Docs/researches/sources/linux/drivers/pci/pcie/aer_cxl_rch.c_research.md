# Research: sources/linux/drivers/pci/pcie/aer_cxl_rch.c

## Purpose

`aer_cxl_rch.c` adds CXL Root Complex Hierarchy handling to the PCIe AER path. It recognizes CXL memory devices below Root Complex Event Collectors and routes standardized RCH internal AER errors to the CXL device driver's error callbacks.

## Important APIs/Data Structures

The file uses `struct aer_err_info` from the PCI private header and PCI driver `err_handler` callbacks. Its externally visible functions are `cxl_rch_handle_error()` and `cxl_rch_enable_rcec()`, declared conditionally in `portdrv.h`. Internal helpers are `is_cxl_mem_dev()`, `cxl_error_is_native()`, `cxl_rch_handle_error_iter()`, `handles_cxl_error_iter()`, and `handles_cxl_errors()`.

## Control Flow

`is_cxl_mem_dev()` accepts only Device 0 Function 0 and the CXL memory class code. `cxl_error_is_native()` checks OS/native AER ownership via global native mode or the host bridge. During AER handling, `cxl_rch_handle_error()` checks whether the reporting device is an RCEC and whether the AER info describes an internal error. If so, it walks associated RCEC devices and calls `cxl_rch_handle_error_iter()`.

The iterator filters for native CXL memory devices, takes a guarded device reference, finds the bound driver's error handlers, and calls either `cor_error_detected()` for correctable errors or `error_detected()` with normal/frozen channel state for nonfatal/fatal errors. `cxl_rch_enable_rcec()` walks the RCEC association to determine whether any native CXL memory devices exist and, if so, unmasks internal correctable and uncorrectable AER errors on the RCEC.

## Dependencies

This file depends on PCI core device/class information, AER error structures, native AER ownership via `pcie_aer_is_native()`, internal-error classification via `is_aer_internal_error()`, RCEC walking, and `pci_aer_unmask_internal_errors()`. It is built under `CONFIG_CXL_RAS`.

## Integration Points

`aer.c` calls `cxl_rch_enable_rcec()` during AER service probe and `cxl_rch_handle_error()` before generic AER handling. `portdrv.h` supplies no-op stubs when CXL RAS is disabled, allowing AER code to call these hooks unconditionally.

## Risks

The filtering is intentionally narrow. If a CXL memory device is not function 0 or does not have the expected class code, it will not receive callbacks. Incorrect native ownership decisions could duplicate firmware handling or miss OS handling. Internal errors are device-specific outside CXL, so unmasking them only when CXL devices are present is important to avoid noisy or ambiguous AER events.

## Test/Build Signals

Build signals include `CONFIG_CXL_RAS` enabled and disabled paths. Runtime signals include the `CXL: Internal errors unmasked` log on qualifying RCECs, CXL driver error callbacks for RCH internal errors, and no action on non-RCEC devices or non-internal AER events. A useful negative signal is no CXL callback when native AER control is absent.
