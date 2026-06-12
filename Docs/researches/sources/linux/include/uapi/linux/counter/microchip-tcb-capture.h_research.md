# Research: sources/linux/include/uapi/linux/counter/microchip-tcb-capture.h

## Purpose
This header defines Microchip TCB capture driver-specific Counter extension and event-channel IDs.

## Important APIs/Data Structures
Capture extension IDs are `COUNTER_MCHP_EXCAP_RA` and `COUNTER_MCHP_EXCAP_RB`. Event-channel IDs identify CV, RA, RB, and RC events through `COUNTER_MCHP_EVCHN_CV`, `COUNTER_MCHP_EVCHN_RA`, `COUNTER_MCHP_EVCHN_RB`, and `COUNTER_MCHP_EVCHN_RC`.

## Control Flow
There is no control flow in the header. Userspace combines these IDs with the generic Counter ABI when watching capture events or reading capture extension values for the Microchip TCB driver.

## Dependencies
The file is standalone but semantically depends on the generic Counter ABI in `counter.h`.

## Integration Points
It integrates Microchip TCB capture hardware, the Linux Counter subsystem, and userspace event watchers that need stable channel numbering.

## Risks
The same numeric channel is intentionally used for CV and RA events, so consumers must interpret IDs in the context of event type/component. Renumbering would break userspace watch configuration.

## Test/Build Signals
Build signals are inclusion by driver-specific userspace. Runtime signals include capture events arriving on expected channels and RA/RB extension values matching hardware capture registers.
