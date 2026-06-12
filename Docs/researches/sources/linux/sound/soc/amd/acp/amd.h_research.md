# Research: sources/linux/sound/soc/amd/acp/amd.h

## Purpose
This is the central ACP hardware and platform header. It defines ACP instance IDs, memory windows, DMA/PDM/I2S constants, core data structures, hardware-ops interfaces, revision-specific resources, and inline helpers used by the PCI, platform, PDM, and generation drivers.

## Important APIs/Data Structures
Key structures are `struct acp_chip_info`, `struct acp_stream`, `struct acp_resource`, and `struct snd_acp_hw_ops`. It declares common platform registration, machine selection, hardware init/deinit/interrupt functions, restore helpers, and config detection. Inline wrappers dispatch hardware ops and `acp_get_byte_count()` reads linear position counters for I2S, BT, HS, and DMIC streams.

## Control Flow
There is no standalone runtime flow, but the inline wrappers are on hot paths: PCI probe/resume calls hardware init and interrupt operations, PCM pointer calls `acp_get_byte_count()`, and platform/generation drivers use constants and prototypes to configure DMA and restore streams.

## Dependencies
It includes ALSA PCM/ASoC headers, `acp_common.h`, and `chip_offset_byte.h`. It depends on revision IDs, register macros, and Linux MMIO accessors being available to inline code.

## Integration Points
Every listed ACP implementation file either includes this header or depends on structures it defines. It connects PCI parent state, child platform device data, PCM stream runtime state, hardware ops, ACPI machine selection, and generation resources.

## Risks
Structure field changes affect many modules. Register/memory-window constants must match silicon revisions, especially ACP70-specific windows. `acp_hw_dis_interrupts()` currently returns `-EOPNOTSUPP` even after invoking `dis_interrupts`, so callers logging errors should account for that behavior.

## Test/Build Signals
Build success across the ACP subset is the main signal. Runtime validation includes correct byte counters for PCM pointer updates, successful hardware ops dispatch, and correct per-revision resource behavior.
