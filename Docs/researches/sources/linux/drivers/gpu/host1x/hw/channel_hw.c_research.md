# Research: sources/linux/drivers/gpu/host1x/hw/channel_hw.c

## Purpose
Implements hardware command submission by translating pinned jobs into host1x opcodes and CDMA push-buffer entries.

## Important APIs/data structures
Defines `host1x_channel_ops` with `init` and `submit`. Internal helpers emit waits, setclass/stream IDs, gathers, syncpoint base synchronization, gather filtering, and submit-complete fence callbacks.

## Control flow
Submit locks the channel, configures stream ID/filtering, assigns the syncpoint to the channel, begins CDMA, programs command sequences, creates a completion fence before flushing to hardware, ends CDMA, and releases the submit lock. HW6+ submissions use MLOCKs, prefence handling, invalid-to-real stream ID transitions, idle fences, and wide gathers; older hardware uses optional serialization, waitbases, setclass, and 32-bit gathers.

## Dependencies
Depends on opcode helpers, uclass/channel/hypervisor register macros, CDMA push helpers, syncpoint max tracking, fence creation, IOMMU stream IDs, and trace/debug command-buffer controls.

## Integration points
Called via `host1x_job_submit()` after job pinning. Its completion fence callback schedules CDMA cleanup, tying hardware syncpoint interrupts back to software queue management.

## Risks
Ordering around fence creation versus hardware flush is critical. Stream-ID programming, MLOCK ownership, wide gather availability, and relative wait thresholds are generation-dependent and security-sensitive.

## Test/build signals
Signals include ftrace submit/gather events, submit-complete callbacks, no WARN from fence callback setup, and working submissions on both legacy and HW6+ paths.
