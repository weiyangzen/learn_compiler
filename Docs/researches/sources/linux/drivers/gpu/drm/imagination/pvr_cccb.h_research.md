# Research: sources/linux/drivers/gpu/drm/imagination/pvr_cccb.h

## Purpose
This header defines the PowerVR client CCB structure and APIs used by queue/job submission code.

## Important APIs/data structures
`struct pvr_cccb` contains firmware object handles, CPU mappings, firmware addresses, byte size, write offset, and wrap mask. `PADDING_COMMAND_SIZE` is the size of a firmware CCB command header. Public APIs cover init/fini, command writing, single and combined KCCB kicks, current-fit checks, total-fit checks, and command-with-header size calculation.

## Control flow
Queue setup initializes a CCCB. Job submission checks whether a command sequence can fit and currently has space, writes command data, and sends a KCCB kick. Queue teardown finalizes firmware objects.

## Dependencies
The header includes firmware interface headers and Linux mutex/types, and forward-declares PowerVR device, firmware object, and HWRT data types.

## Integration points
It is included by context, queue, and job code that owns per-context client command buffers.

## Risks
The helpers encode an important policy: a command sequence must fit within half the CCCB to simplify wrap/fencing logic. Callers must respect this or risk needing unsupported multi-stage padding.

## Test/build signals
Build signal validates firmware struct visibility. Runtime signal is successful queue submissions with no command-size alignment warnings.
