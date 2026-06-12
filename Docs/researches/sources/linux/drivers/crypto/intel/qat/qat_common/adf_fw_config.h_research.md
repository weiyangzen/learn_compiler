# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_fw_config.h

## Purpose
This header defines the compact firmware-object mapping structure reused by families that load multiple service-specific firmware objects.

## Important APIs/Data Structures
Important data is `enum adf_fw_objs` and `struct adf_fw_config { u32 ae_mask; enum adf_fw_objs obj; }`.

## Control Flow
There is no runtime flow in the header. Families build static arrays of this structure, and the common accelerator-engine loader reads them through family callbacks.

## Dependencies
It depends only on surrounding type support and is consumed directly by the gen4 and gen6 hw-data sources in this subset.

## Integration Points
It is the small data contract between family hw-data and the generic multi-object firmware loader logic.

## Risks
The main risk is enum or table drift. New object kinds require coordinated changes in family name tables and loader assumptions.

## Test/Build Signals
Signals are successful build inclusion and later correct use by family firmware-loading callbacks. There are no tests in the header.
