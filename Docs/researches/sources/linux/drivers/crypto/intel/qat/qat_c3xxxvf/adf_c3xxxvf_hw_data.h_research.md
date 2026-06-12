# Research: sources/linux/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.h

## Purpose
This header defines a fixed 1-accelerator, 1-engine, 1-bank VF-visible resource model for the C3xxx VF path. It gives the common runtime enough static information to size ring and BAR handling without probing PF-only resources.

## Important APIs/Data Structures
The important data is the `ADF_*IOV_*` BAR, mask, ring-offset, and bank-count constants, plus the exported VF hw-data init/cleanup prototypes.

## Control Flow
There is no executable control flow here; the paired VF hw-data source turns these constants into a callback table stored in `adf_hw_device_data`.

## Dependencies
It depends only on the surrounding driver types and is consumed by the VF probe and VF hw-data source files.

## Integration Points
It is the compile-time side of the PF/VF contract that lets the common transport and config code treat the VF as a reduced-capability QAT device.

## Risks
The main risk is under-describing a future VF layout. Because the resource model is hard-coded, any PF/VF ABI change must update these constants everywhere they are assumed.

## Test/Build Signals
Signals are successful build inclusion and correct VF ring/BAR behavior at runtime. There are no tests in the header.
