# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-tx.h

## Purpose
`vivid-radio-tx.h` declares the vivid radio transmitter write/poll and modulator ioctl helpers.

## Important APIs/Data Structures
The header exports `vivid_radio_tx_write()`, `vivid_radio_tx_poll()`, `vidioc_g_modulator()`, and `vidioc_s_modulator()`, using V4L2 file, poll, and modulator types.

## Control Flow
Core file-operation/ioctl registration routes transmitter userspace calls to these functions. The implementation handles RDS block I/O and modulator state.

## Dependencies
It assumes the including translation unit has V4L2, file, userspace pointer, poll, and `loff_t` types available.

## Integration Points
Included by `vivid-radio-tx.c`, kthread files, and likely core vivid ioctl tables outside this subset.

## Risks
Prototype drift would break ioctl/file-operation binding. The functions are meaningful only for radio TX device instances with matching capability flags.

## Test/Build Signals
Build catches prototype mismatch. Runtime signals are transmitter write/poll and modulator ioctls resolving to these helpers.
