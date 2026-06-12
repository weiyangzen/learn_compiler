# Research: sources/linux/include/sound/hda-mlink.h

## Purpose
This header declares Intel HDA extended multi-link helper APIs used by SOF HDA multi-link support. It abstracts initialization, link counts, interrupts, synchronization, power, SoundWire link-device IDs, stream-channel mapping, offload, suspend/resume, and microphone privacy state.

## Important APIs/Data Structures
When `CONFIG_SND_SOC_SOF_HDA_MLINK` is enabled, functions operate on `struct hdac_bus` and sometimes return `struct hdac_ext_link` or `struct mutex`. APIs include `hda_bus_ml_init/free/resume/suspend/put_all/reset_losidv`, `hdac_bus_eml_get_count`, interrupt enable/check, sync period and sync arm/go/wait helpers, command sync checks, power up/down locked and unlocked variants, SoundWire-specific wrappers, LSDIID get/set, stream channel mapping, hlink getters for SSP/DMIC/SDW, offload enable, and ACE3+ mic privacy helpers. Disabled builds get no-op or false/NULL/zero inline stubs.

## Control Flow
Typical enabled flow is initialize multi-link state for an HDA bus, query available links, power specific extended links or SoundWire sublinks, configure synchronization periods, arm/go sync, map SoundWire stream channels, enable interrupts or offload, then suspend/resume or power down as needed. Callers choose locked versus unlocked variants based on mutex ownership.

## Dependencies
The header forward-declares HDA bus/link types but uses `bool`, `u16`, `u32`, and `struct mutex`, so including code must have kernel type definitions available. Behavior is gated by `CONFIG_SND_SOC_SOF_HDA_MLINK`.

## Integration Points
SOF HDA drivers and HDA/SoundWire bridge code use this interface to manage Intel extended links without embedding register details. Disabled stubs let callers compile even when multi-link support is absent.

## Risks
The locked/unlocked split requires strict caller discipline; using an unlocked helper without holding the appropriate mutex can race power, sync, or interrupt state. Disabled stubs return success for many operations, so callers must not assume hardware was actually configured when the config option is off.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_SND_SOC_SOF_HDA_MLINK` both enabled and disabled. Runtime signals include correct link counts, successful power transitions, sync completion, SoundWire channel mapping, interrupt delivery, offload enablement, suspend/resume stability, and mic privacy state changes on ACE3+ systems.
