# Research: sources/linux/sound/soc/sof/ops.c

## Purpose
Provides shared SOF register update helpers and DSP panic handling.

## Important APIs/Data Structures
Exports PCI and DSP update helpers for 32-bit and 64-bit registers plus forced updates, and `snd_sof_dsp_panic()`. Uses `sdev->hw_lock`, `sdev->dsp_oops_offset`, firmware state, and debug dump flags.

## Control Flow
Update helpers read a register, merge masked bits, compare against the old value, and write only when changed, with locked wrappers using `hw_lock`. Forced update always writes. Panic handling records or checks the oops offset, emits debug dumps, marks fatal panics as `SOF_FW_CRASHED`, and notifies trace.

## Dependencies
Depends on PCI config access for PCI helpers, SOF register read/write wrappers from `ops.h`, debug dump support, firmware state helpers, and trace crash notification.

## Integration Points
Platform code uses these helpers for clock/reset/boot register sequences. IPC/request handlers call `snd_sof_dsp_panic()` on panic notifications.

## Risks
Unlocked helpers require callers to hold appropriate serialization. Panic offset mismatch is warned but not fatal. Register update semantics may not suit write-one-clear fields unless the forced or specific helper is chosen intentionally.

## Test/Build Signals
Exported symbols are used by platform modules. Runtime validation includes register bit transitions during boot/PM and panic dump behavior after firmware exceptions.
