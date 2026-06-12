# Research: sources/linux/drivers/misc/ocxl/pci.c

## Purpose
Implements the generic OCXL PCI driver binding for IBM OpenCAPI devices using the generic device ID.

## Important APIs/Data Structures
Defines `ocxl_pci_tbl`, `ocxl_probe()`, `ocxl_remove()`, and exported `struct pci_driver ocxl_pci_driver`. It works with `struct ocxl_fn`, `struct ocxl_afu`, and the AFU list returned by `ocxl_function_afu_list()`.

## Control Flow
Probe opens the OCXL function, stores it in PCI driver data, obtains the AFU list, and attempts to register each AFU as a file device. Remove retrieves the function, unregisters each AFU file, and closes the function. Shutdown reuses remove.

## Dependencies
Depends on PCI core, module device tables, OCXL function open/close APIs, AFU enumeration, and file-registration helpers declared in `ocxl_internal.h`.

## Integration Points
Registered by `main.c`. It bridges PCI discovery to OCXL AFU file/sysfs creation and depends on lower-level configuration parsing implemented outside this listed subset.

## Risks
AFU registration failures are logged but do not fail probe, so a partially exposed function can exist if individual AFUs fail to register. Remove assumes the AFU list remains valid until `ocxl_function_close()`.

## Test/Build Signals
Build should include a PCI modalias for IBM vendor ID `0x062B`. Runtime signals include successful AFU device creation on probe and matching AFU cleanup on remove or shutdown.
