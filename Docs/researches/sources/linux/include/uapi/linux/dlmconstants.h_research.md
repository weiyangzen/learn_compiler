# Research: sources/linux/include/uapi/linux/dlmconstants.h

## Purpose
This header defines stable DLM constants for lockspace/resource name lengths, lock modes, lock operation flags, and DLM-specific return codes.

## Important APIs/Data Structures
Name limits are `DLM_LOCKSPACE_LEN` and `DLM_RESNAME_MAXLEN`. Lock modes range from invalid and null through concurrent read/write, protected read/write, and exclusive. Lock flags include no-queue, cancel, convert, value-block handling, queued conversions, deadlock conversion handling, persistent/orphan locks, expedite/no-order/head-queue behavior, alternate PR/CW modes, force unlock, and deprecated timeout. Return codes include `DLM_ECANCEL` and `DLM_EUNLOCK`.

## Control Flow
There is no executable flow. DLM APIs and device requests use these constants to describe lock compatibility level and request behavior; completion paths return the defined DLM-specific codes where errno does not suffice.

## Dependencies
The file is standalone.

## Integration Points
It integrates `dlm.h`, DLM device requests, clustered lock users, and distributed filesystem code that maps logical lock operations onto DLM modes and flags.

## Risks
Lock mode and flag values are ABI. Misusing conversion, value-block, no-queue, or deadlock flags can cause deadlocks, stale LVB data, or unexpected grants. Deprecated flags are reserved and should not be reused by consumers.

## Test/Build Signals
Build signals are DLM clients compiling with these constants. Runtime signals include expected compatibility behavior for each lock mode, correct no-queue and cancel outcomes, DLM-specific unlock/cancel completion codes, and value-block validity handling.
