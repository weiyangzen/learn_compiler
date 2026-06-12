# Research: sources/linux/sound/firewire/iso-resources.c

## Purpose

Provides shared helpers for allocating, updating, and freeing FireWire isochronous channel and bandwidth resources.

## Important APIs and Data Structures

Exports `fw_iso_resources_init()`, `fw_iso_resources_destroy()`, `fw_iso_resources_allocate()`, `fw_iso_resources_update()`, and `fw_iso_resources_free()`. Internal helpers calculate packet bandwidth, estimate current overhead from gap count, and wait after bus reset.

## Control Flow

Allocation records card generation and overhead, waits until one second after bus reset, asks FireWire core to allocate a channel/bandwidth pair, retries on generation races, and marks the resource allocated. Update reallocates the same channel after bus reset. Free releases the channel/bandwidth pair if allocated.

## Dependencies

Depends on Linux FireWire core resource management, card locks/generation/reset timing, mutexes, jiffies, and FireWire speed constants.

## Integration Points

Used by multiple FireWire audio drivers to reserve channels for AMDTP streams or iSight receive contexts.

## Risks

The bandwidth model is intentionally pessimistic and gap-count-derived. Allocation is interruptible and can return `-ERESTARTSYS`. Callers must call update after bus resets and free on stop; destroy warns if still allocated.

## Test and Build Signals

Signals include channel allocation under load, correct `-EBUSY` diagnostics when exhausted, successful same-channel update after bus reset, and no destroy warnings during driver unload.
