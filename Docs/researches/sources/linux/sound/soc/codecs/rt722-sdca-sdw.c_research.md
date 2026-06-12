# Research: sources/linux/sound/soc/codecs/rt722-sdca-sdw.c

## Purpose
This file is the SoundWire bus driver for the RT722 SDCA codec. It creates a single variable-width MBQ-aware regmap, declares SoundWire port and lane capabilities, handles SDCA cascade interrupts for jack/button events, drives attach-time hardware initialization, and manages suspend/resume cache and interrupt state.

## Important APIs/Data Structures
`rt722_sdca_mbq_size()` classifies each readable address as 1-byte, 2-byte, or unavailable and is installed through `struct regmap_sdw_mbq_cfg rt722_mbq_config`. `rt722_sdca_regmap` uses 32-bit addresses and 16-bit values with readable and volatile callbacks. `rt722_sdca_slave_ops` provides `read_prop`, `interrupt_callback`, and `update_status`; the ID table matches Realtek SDW part 0x722.

The interrupt callback stores SDCA interrupt status in `struct rt722_sdca_priv`, clears SDCA_0 and SDCA_8 status with retry checks, and schedules delayed jack detection when an SDCA cascade is reported and interrupts are not suspended.

## Control Flow
Probe creates the regmap via `devm_regmap_init_sdw_mbq_cfg()` and calls `rt722_sdca_init()`. `read_prop` reads lane mapping, sets source ports 2/6 and sink ports 1/3, configures full DPNs, enables paging, wake capability, three-lane control, and sets a 900-unit clock-stop timeout. On attach, `update_status` restores SDCA interrupt masks if jack detection is active and calls `rt722_sdca_io_init()` unless hardware is already initialized.

Suspend cancels jack/button delayed work and switches the regmap to cache-only mode. System suspend first masks SDCA_0 and SDCA_8 under `disable_irq_lock`. Resume waits for reinitialization if the slave detached; otherwise it re-enables interrupt masks when needed, clears `unattach_request`, disables cache-only mode, and syncs the regmap.

## Dependencies
The file depends on SoundWire core/registers, regmap's SoundWire MBQ configuration helper, runtime/system PM, module support, `rt722-sdca.h`, and default values from `rt722-sdca-sdw.h`.

## Integration Points
It is the bus side of the codec core in `rt722-sdca.c`. The declared SoundWire ports correspond to AIF1 headphone/headset, AIF2 speaker, and AIF3 DMIC paths. Interrupt status fields and scheduled delayed work are consumed by the codec core's jack and HID button handlers.

## Risks
The MBQ size table is large and hand-maintained; missing an address can make a valid control unreadable, while a wrong byte width corrupts transactions. Interrupt handling races with system suspend are mitigated by a mutex but still depend on correct mask restoration after attach/resume. Unlike RT721, RT722 uses one combined regmap, so cache invalidation or width classification mistakes affect both SDCA controls and vendor-index accesses.

## Test/Build Signals
Build requires SoundWire MBQ regmap support, ASoC, and runtime PM. Runtime validation should confirm 0x722 enumeration, byte/word access to representative SDCA and vendor registers, correct port capabilities, attach-triggered presets, jack/button interrupt delivery, suspend interrupt masking, resume regcache sync, and lane-control handling.
