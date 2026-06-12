# Research: sources/gcc/libgomp/config/gcn/oacc-target.c

## Purpose
This file provides the single global lock variable used for oversized OpenACC reductions on AMD GCN.

## Important APIs/Data Structures
Its only exported object is `unsigned volatile __reduction_lock = 0`.

## Control Flow
There is no local logic; consumers elsewhere synchronize by reading and writing this shared lock word during reductions larger than 64 bits.

## Dependencies
It depends on compiler-generated or runtime reduction code expecting a global symbol named `__reduction_lock`.

## Integration Points
This symbol forms part of the target ABI between compiler-emitted OpenACC reduction code and the device runtime.

## Risks
One global lock serializes all oversized reductions, so contention can become a bottleneck if many unrelated reductions overlap.

## Test/Build Signals
Signals include successful linking of oversized reduction code and correct mutual exclusion for those reduction paths on GCN.
