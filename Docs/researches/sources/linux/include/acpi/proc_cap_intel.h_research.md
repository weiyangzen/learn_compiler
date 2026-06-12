# Research: sources/linux/include/acpi/proc_cap_intel.h

## Purpose
Defines Intel ACPI processor capability bit masks used to describe processor power, performance, throttling, and coordination features.

## Important APIs/Data Structures
The header is macro-only. It defines individual capability bits such as `ACPI_PROC_CAP_P_FFH`, C-state/T-state FFH bits, SMP coordination bits, and grouped capability masks including EST and C-state capability combinations.

## Control Flow
There is no runtime flow. Other code tests or combines these masks when constructing or evaluating processor driver capability buffers.

## Dependencies
No external headers are included. The constants are plain preprocessor integer masks.

## Integration Points
Used by ACPI processor and Intel-related CPU power-management paths, especially around `_PDC` or capability negotiation with firmware.

## Risks
Bit positions are firmware ABI. Incorrect grouping changes what capabilities Linux advertises to ACPI firmware, potentially altering available P/C/T-state methods.

## Test/Build Signals
Build signal is inclusion by processor code. Runtime signal is correct processor power/performance feature exposure and absence of missing-method regressions after firmware capability negotiation.
