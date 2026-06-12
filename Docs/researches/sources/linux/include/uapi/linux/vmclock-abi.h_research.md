# Research: sources/linux/include/uapi/linux/vmclock-abi.h

## Purpose
Defines a shared-memory virtual machine clock ABI that exposes precise time, counter correlation, error bounds, leap/smear metadata, disruption flags, and notification fields.

## Important APIs/data structures
`struct vmclock_abi` is the central shared page format. Constants define magic value, counter IDs, time types, validity/disruption flags, status, smear modes, and leap-second states.

## Control flow
A consumer validates magic/version/size, reads the sequence counter consistently, interprets counter and time fields with period/epoch/error metadata, and observes flags for synchronization status, disruption warnings, generation counters, and notifications.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by guest timekeeping code and hypervisors that provide a memory-mapped paravirtual clock source.

## Risks
Seqlock-style reads must be correct to avoid torn timestamps. Time scale, leap, smear, and error-bound flags are subtle and can break clock correctness if ignored.

## Test/build signals
Signals include shared-page ABI compile checks, monotonic reads, cross-CPU consistency, host time changes, leap/smear metadata validation, and notification/generation counter tests.
