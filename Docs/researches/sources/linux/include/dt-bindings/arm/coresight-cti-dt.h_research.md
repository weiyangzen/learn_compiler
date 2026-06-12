# Research: sources/linux/include/dt-bindings/arm/coresight-cti-dt.h

## Purpose
Defines device-tree numeric constants for CoreSight CTI trigger signal types.

## Important APIs/Data Structures
The macro set maps general, processing-element, ETM, sink, STM, and ELA trigger names to integer IDs from `GEN_IO` through `ELA_DBGREQ`, with `CTI_TRIG_MAX` set to 25.

## Control Flow
No executable flow exists. Device-tree sources use these constants in CTI trigger descriptions, and drivers interpret the resulting integer IDs.

## Dependencies
Self-contained preprocessor definitions with GPL-2.0 binding header licensing.

## Integration Points
Integrates CoreSight CTI DT descriptions with kernel CTI trigger decoding without hard-coded numbers in DTS files.

## Risks
The numeric IDs are binding ABI; renumbering changes existing device trees. New trigger types must preserve `CTI_TRIG_MAX` semantics.

## Test/Build Signals
Build signals are DTS/preprocessor inclusion. Runtime signals include CTI drivers recognizing trigger names and wiring expected debug/trace events.
