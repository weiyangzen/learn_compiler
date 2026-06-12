# Research: sources/linux/sound/firewire/fireworks/fireworks.c

## Purpose

Implements Fireworks core driver binding, card allocation, hardware capability discovery, module parameters, device ID matching, and lifecycle management.

## Important APIs and Data Structures

Important functions are `efw_probe()`, `efw_update()`, `efw_remove()`, `efw_card_free()`, and `get_hardware_info()`. Module parameters control card index/id/enable and response-buffer behavior. The ID table covers Loud/Mackie, Echo, and Gibson Fireworks devices.

## Control Flow

Probe reserves a card index, allocates an ALSA card with `struct snd_efw`, initializes locks and response queue, registers the instance for transactions, reads hardware info, initializes streams/proc/MIDI/PCM/hwdep, and registers the card. Update notifies transaction queues of bus reset and updates streams.

## Dependencies

Depends on FireWire bus APIs, ALSA card APIs, Fireworks command/stream/proc/MIDI/PCM/hwdep/transaction helpers, and hardware info structures from `fireworks.h`.

## Integration Points

This is the device hotplug integration point. Hardware info populates supported rates, PCM channel counts, MIDI port counts, metering groups, quirks, and card names used by all other Fireworks files.

## Risks

Hardware info validation protects fixed arrays and AM824 limits; failures must unwind card index and transaction instance state. Response-buffer module size is clamped, but userspace readers can still lag behind response production.

## Test and Build Signals

Signals include card registration for all matched IDs, correct longname/model data, supported rates/channels populated from hardware info, quirk flags set for affected models, and clean update/remove behavior.
