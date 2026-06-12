# Research: sources/linux/drivers/input/misc/cs40l50-vibra.c

## Purpose
This file implements the input force-feedback vibra driver for Cirrus Logic CS40L50 haptic hardware. It exposes one custom periodic effect slot, maps effects to ROM/RAM/open-wavetable DSP indices, supports optional GPIO-trigger mappings, uploads open wavetable data, and serializes upload/play/erase operations through a private ordered workqueue.

## Important APIs and Data Structures
`enum cs40l50_bank_type` distinguishes RAM, ROM, and OWT waveform banks. `struct cs40l50_bank` describes each bank's index range. `struct cs40l50_effect` tracks an uploaded input effect ID, bank type, GPIO mapping register, and DSP index.

`struct cs40l50_vibra_dsp` describes the firmware-facing registers and DSP command values. `struct cs40l50_vibra` stores device/regmap/input/workqueue/effect-list state. `struct cs40l50_work` passes effect data and errors between input callbacks and workers.

Input FF callbacks are `cs40l50_add()`, `cs40l50_playback()`, and `cs40l50_erase()`.

## Control Flow
Probe gets the parent `struct cs40l50`, allocates vibra state and input device, enables `FF_PERIODIC` and `FF_CUSTOM`, creates one FF effect slot, installs upload/playback/erase callbacks, initializes the effect list, creates an ordered high-priority workqueue, registers cleanup for the workqueue, and registers the input device.

Upload accepts only custom periodic effects. It copies user custom data, queues stack-backed work, waits for completion, and frees the copy. The worker resumes the device, finds or allocates an effect, determines bank type and index, programs GPIO mapping if requested, uploads OWT data when needed, and adds new effects to the list.

Playback allocates work atomically. Positive values queue repeated DSP writes of the effect index with sleeps based on replay length; nonpositive values queue a stop command. Erase queues stack-backed work, disables GPIO mapping, deletes OWT effects from DSP when needed, adjusts later OWT indices, removes the list entry, and returns the worker error.

## Dependencies
The driver depends on the CS40L50 MFD core and DSP write helper, regmap, runtime PM, Linux input force-feedback support, workqueues, list management, bitfield helpers, and platform-device matching.

## Integration Points
It binds to platform ID `cs40l50-vibra` under a CS40L50 parent. Userspace interacts through the input FF API with one custom periodic effect. Custom data encodes bank/type/index or OWT waveform payload; trigger button bits encode GPIO number and edge fields.

## Risks
Only one effect slot is exposed, while the internal list still handles updates and OWT index compaction. Custom data length and content drive bank selection; malformed data can select unsupported banks or out-of-range indices. Playback worker ignores DSP write errors during repeated playback. Stop-worker leaks `work_data` if `pm_runtime_resume_and_get()` fails because it returns before `kfree()`.

## Test and Build Signals
Build requires CS40L50 MFD headers and input FF support. Runtime tests should verify probe under the parent MFD, custom periodic upload rejection/acceptance, ROM/RAM index bounds, OWT upload sizing and push command, GPIO mapping writes and disable on erase, serialized upload/play/erase ordering, runtime PM get/put balance, playback stop command, and cleanup of the ordered workqueue.
