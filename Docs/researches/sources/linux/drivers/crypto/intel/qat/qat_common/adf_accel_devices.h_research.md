# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_accel_devices.h

## Purpose
This header is the core shared type contract for the common QAT stack. It defines PCI IDs, capability bits, BAR and IRQ containers, the large `adf_hw_device_data` callback table, helper sub-vtables, and the `adf_accel_dev` structure that every common and family source mutates.

## Important APIs/Data Structures
Important data structures are `adf_hw_device_data`, `adf_accel_dev`, `adf_hw_csr_ops`, `adf_pfvf_ops`, `adf_dc_ops`, `adf_ras_ops`, and the BAR/PCI helper structs. The CSR access macros and `GET_*` helpers are also central APIs because many sources use them instead of open-coding field access.

## Control Flow
The header itself has no runtime algorithm, but nearly all control flow in the driver pivots through callback tables and fields defined here. Family hw-data sources populate the tables; common code consumes them for firmware load, admin comms, transport, reset, PM, RL, and telemetry.

## Dependencies
It depends on several other common headers because it is the shared glue layer: anti-rollback, config-common, DC, RL, telemetry, PF/VF messaging, and hardware definitions.

## Integration Points
This is the ABI seam between family-specific probe/hw-data code and the generic common runtime. Changes here ripple broadly across the listed files.

## Risks
The biggest risk is silent semantic drift in callback fields or shared structs. Because many capabilities are represented by nullable or family-specific callbacks, wrong assumptions in common code can cause subtle runtime breakage rather than compile errors.

## Test/Build Signals
The build signal is broad: if this header is wrong, large parts of the QAT tree stop compiling. There are no tests inside the header.
