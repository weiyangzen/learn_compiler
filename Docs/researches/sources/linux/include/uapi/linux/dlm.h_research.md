# Research: sources/linux/include/uapi/linux/dlm.h

## Purpose
This header exposes core userspace-facing Distributed Lock Manager types and lockspace flags.

## Important APIs/Data Structures
`dlm_lockspace_t` is an opaque lockspace type. `struct dlm_lksb` is the lock status block containing status, lock ID, status flags, and a lock-value-block pointer. Status flags include `DLM_SBF_DEMOTED`, `DLM_SBF_VALNOTVALID`, and `DLM_SBF_ALTMODE`. Lockspace flags include deprecated `DLM_LSFL_TIMEWARN`, `DLM_LSFL_NEWEXCL`, and a reserved in-kernel bit.

## Control Flow
DLM lock operations write results into the lock status block. New locks receive an assigned lock ID; conversions identify the lock by that ID; completion status is available before the AST callback runs.

## Dependencies
The header depends on `linux/dlmconstants.h` for lock modes/flags and Linux fixed-width types.

## Integration Points
It integrates DLM libraries, clustered filesystems, userspace lock managers, and the DLM device interface.

## Risks
Consumers must interpret negative errno-style status values and DLM-specific completion codes correctly. LVB validity, demotion, and alternate-mode flags directly affect distributed consistency.

## Test/Build Signals
Build signals include DLM clients compiling with lock constants. Runtime signals include successful lock acquisition/conversion/unlock, expected `-EAGAIN` for no-queue conflicts, and correct AST/LKSB status propagation.
