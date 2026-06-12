# Research: sources/linux/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.h

## Purpose
This header is the compile-time hardware map for the C3xxx PF. It defines BAR IDs, accelerator/engine masks, softstrap offset, AE-to-function mapping sizes, frequency bounds, and firmware names and declares the family hw-data init/cleanup entry points consumed by the family PCI driver.

## Important APIs/Data Structures
Important data is the family BAR numbering, topology limits, fuse-related masks, and `ADF_*_FW`/`ADF_*_MMP` firmware-name macros. The only APIs are the exported hw-data init/cleanup function prototypes.

## Control Flow
There is no runtime control flow in the header. The paired hw-data source consumes these constants to populate `adf_hw_device_data`, and the family driver uses them indirectly through the callback table built there.

## Dependencies
It depends only on basic kernel unit helpers and on the forward use of `struct adf_hw_device_data` through the function declarations.

## Integration Points
It is the constant side of the contract between the family probe file, the family hw-data implementation, and the common firmware loader.

## Risks
The main risk is stale hardware metadata. A wrong mask, BAR index, or firmware name will compile but later produce incorrect engine discovery, bad CSR access, or firmware load failures.

## Test/Build Signals
Signals are successful inclusion by the family source files and correct runtime interpretation of the constants. There are no tests in the header.
