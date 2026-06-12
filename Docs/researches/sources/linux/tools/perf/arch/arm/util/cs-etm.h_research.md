# Research: sources/linux/tools/perf/arch/arm/util/cs-etm.h

## Purpose
Declares the Arm CoreSight ETM auxtrace recorder initializer.

## Important APIs/Data Structures
- `struct auxtrace_record *cs_etm_record_init(int *err);` creates a recorder and returns error status through `err`.

## Control Flow
The header contains no flow; callers invoke the initializer when a CoreSight ETM PMU event is selected.

## Dependencies
Uses an incomplete `struct auxtrace_record`, so includers do not need the full auxtrace definition for the prototype.

## Integration Points
Included by ARM auxtrace selection and PMU initialization code.

## Risks
The caller must check both return pointer and `err`; NULL can mean no PMU or allocation failure depending on `err`.

## Test/Build Signals
Successful builds link this prototype to `cs-etm.c`. Runtime selection of a CoreSight event should call the initializer.
