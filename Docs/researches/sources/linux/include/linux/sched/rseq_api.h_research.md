# Research: sources/linux/include/linux/sched/rseq_api.h

## Purpose
Compatibility forwarding header for restartable sequence APIs.

## Important APIs/Data Structures
No local APIs are declared. It includes `linux/rseq.h`, which provides the rseq interface.

## Control Flow
Only preprocessor forwarding occurs.

## Dependencies
Depends entirely on `linux/rseq.h` and its architecture/task integration.

## Integration Points
Allows code to include a scheduler-namespaced rseq API path while using the central rseq header implementation.

## Risks
No local guard or abstraction exists in this shim; dependency breadth and config behavior come from `linux/rseq.h`.

## Test/Build Signals
Build signal is successful compilation of legacy rseq include users across rseq-enabled and disabled configs.
