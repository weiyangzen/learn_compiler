# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg_services.h

## Purpose
This header declares the service taxonomy and parser/query helpers used by newer QAT families. It separates base services from the extended `dcc` service and defines the composed modes returned by `adf_get_service_enabled()`.

## Important APIs/Data Structures
Important data is `enum adf_base_services`, `enum adf_extended_services`, `enum adf_composed_services`, and `MAX_NUM_CONCURR_SVC`. The important APIs are the parse/query helpers declared here.

## Control Flow
There is no runtime flow in the header. The paired source implements the parsing and mask logic, while family hw-data consumes the enums and helpers.

## Dependencies
It depends on config-string constants and is consumed by service parsing and family hw-data.

## Integration Points
It is the type-level bridge between the config database’s string values and the service-aware hardware layout logic in gen4/gen6.

## Risks
The main risk is enum drift because the enum values double as bit positions and table indices across several files.

## Test/Build Signals
Signals are successful compilation of parser code and family consumers. There are no tests in the header.
