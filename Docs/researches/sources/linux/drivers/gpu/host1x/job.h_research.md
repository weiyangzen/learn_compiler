# Research: sources/linux/drivers/gpu/host1x/job.h

## Purpose
Defines internal job command records used to represent gathers, waits, and buffer unpin data.

## Important APIs/data structures
`struct host1x_job_gather`, `struct host1x_job_wait`, `struct host1x_job_cmd`, and `struct host1x_job_unpin_data` describe queued command fragments and resources; `host1x_job_dump()` is declared for diagnostics.

## Control flow
Job construction appends gather or wait commands to the `cmds` array. Pinning fills DMA bases and unpin data, while channel submission consumes the command union to emit hardware opcodes.

## Dependencies
Uses DMA address and direction types plus host1x BO/mapping types declared by public host1x headers.

## Integration points
Included by job, channel, CDMA, and hardware submission code. The command union is the handoff format from client-facing job builders to the hardware opcode layer.

## Risks
The `handled` flag deduplicates gather backing buffers; stale state across reuse would be unsafe, so jobs must be freshly allocated/zeroed.

## Test/build signals
Compile coverage comes from command producers and consumers. Runtime signal is correct gather/wait ordering in submitted jobs.
