# Research: sources/linux/include/linux/adxl.h

## Purpose
This header declares an address translation interface backed by an ACPI DSM, exposing component names and address decode results.

## Important APIs/Data Structures
`adxl_get_component_names()` returns component-name strings. `adxl_decode()` decodes a physical address into component values supplied by the caller.

## Control Flow
Callers query component labels, allocate storage for component values, then request decoding for an address. Implementation details live outside this header.

## Dependencies
It depends on 64-bit address/value types and ACPI DSM implementation elsewhere.

## Integration Points
RAS, memory-error, or platform diagnostics can use this to present decoded address topology.

## Risks
Callers must size the `component_values` array according to the component-name list. DSM availability and firmware correctness drive result quality.

## Test/Build Signals
Signals include successful build of ACPI diagnostic users and runtime decode results on firmware exposing the ADXL DSM.
