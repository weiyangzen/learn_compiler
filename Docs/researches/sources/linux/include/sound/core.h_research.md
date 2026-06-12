# Research: sources/linux/include/sound/core.h

## Purpose
This is the main ALSA kernel core header. It defines sound-card and ALSA-device lifecycles, minor-device registration, card registration/freeing, power helpers, DMA helpers, debug macros, PCI quirk helpers, and async notification helpers.

## Important APIs/Data Structures
`SNDRV_CARDS` and `CONFIG_SND_MAJOR` define card/minor capacity and major number. `enum snd_device_type` orders registered device classes, and `enum snd_device_state` tracks build/registered/disconnected state. `struct snd_device_ops` supplies free/register/disconnect callbacks, while `struct snd_device` links a card-owned logical device. `struct snd_card` is the central object containing identity strings, module/private data, device lists, control lists and locks, proc/debugfs roots, file tracking, shutdown state, sysfs device, PM state, memory accounting, and optional OSS mixer state. APIs allocate/register/unregister minor devices, create/free/register cards, manage card files/components/devattrs, register/free/disconnect logical devices, handle ISA DMA, release resources, look up PCI quirks, and manage fasync notifications.

## Control Flow
Drivers create a card with `snd_card_new()` or managed `snd_devm_card_new()`, attach logical devices using `snd_device_new()`, register them individually or via `snd_card_register()`, then disconnect/free on remove. Minor-device registration exposes file operations under the ALSA major. PM helpers gate operations around card power state when `CONFIG_PM` is enabled. Debug macros emit warnings only in debug builds.

## Dependencies
The header includes Linux device, scheduler, mutex, rwsem, PM, stringify, printk, and xarray support. It references PCI, modules, completions, file operations, resources, debugfs, procfs, and ALSA control power constants from included ABI headers.

## Integration Points
Nearly all ALSA subsystem headers and drivers depend on `struct snd_card` and `snd_device_*` lifecycle APIs. `sound/control.h` uses the card control fields, PCM/compress/rawmidi/timer devices register as `snd_device` entries, and platform/PCI drivers use card creation and quirk helpers.

## Risks
Device registration order follows `enum snd_device_type`, so adding or misclassifying a type can affect teardown/register sequencing. `snd_card` has multiple locks for controls, files, memory, and PM; callers must use the matching helper APIs. Non-PM builds stub power helpers, so code must not rely on side effects there. Minor registration must pair unregister and avoid stale `private_data`.

## Test/Build Signals
Build signals include dynamic/static minors, PM/non-PM, debug/non-debug, OSS emulation, ISA DMA, gameport, PCI, and fast control lookup configurations. Runtime signals include card nodes appearing, logical devices registering in order, clean disconnect/free with open files, correct power wait/reference behavior, quirk lookup matches, and no leaked DMA/resource allocations.

