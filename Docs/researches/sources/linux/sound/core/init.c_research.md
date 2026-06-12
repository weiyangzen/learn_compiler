# Research: sources/linux/sound/core/init.c

## Purpose
This file owns core ALSA card lifecycle: allocation, slot assignment, registration, sysfs identity, disconnect/hotplug behavior, file monitoring, proc card summaries, component strings, and power-state wait helpers.

## Important APIs/Data Structures
Important globals are `snd_cards[]`, `snd_cards_lock`, and `snd_card_mutex`. `struct snd_monitor_file` tracks open files for forced disconnect. Public APIs include `snd_card_new()`, `snd_devm_card_new()`, `snd_card_register()`, `snd_card_disconnect()`, `snd_card_disconnect_sync()`, `snd_card_free_when_closed()`, `snd_card_free()`, `snd_card_file_add()`, `snd_card_file_remove()`, `snd_card_ref()`, `snd_card_set_id()`, and power wait helpers.

## Control Flow
Card allocation chooses a slot from requested index/module slot rules, initializes device/control/info/list/PM state, and creates the control and info roots before userspace can access the card. Registration adds the card device, registers all attached ALSA devices, chooses a unique card id, publishes the card in `snd_cards[]`, registers proc info, and notifies OSS mixer emulation. Disconnect marks shutdown, swaps open file operations to `snd_shutdown_f_ops`, wakes PM waiters, notifies devices and OSS, unregisters sysfs/proc/debugfs, removes the card from global lookup, and syncs power refs. Free waits for the card device release path to call `snd_card_do_free()`.

## Dependencies
It depends on Linux device model, devres, file operations, debugfs, PM wait queues, ALSA control/info/device layers, and optional OSS mixer callbacks.

## Integration Points
Every ALSA card driver enters through this file. `hwdep.c`, `mixer_oss.c`, proc info, and card-owned device registration all rely on its lifecycle ordering.

## Risks
Open-file replacement during disconnect is concurrency-sensitive and must preserve release callbacks. Managed-card devres ordering is explicitly guarded by `snd_card_free_on_error()`. Card id generation must avoid reserved `/proc/asound` names and collisions. Double-free prevention relies on `card->releasing`.

## Test/Build Signals
Signals include successful probe/remove, hot-unplug with open file descriptors returning `-ENODEV`, stable `/sys/class/sound/cardN/id`, `/proc/asound/cards`, and no hangs in `snd_card_disconnect_sync()` or `snd_card_free()`.
