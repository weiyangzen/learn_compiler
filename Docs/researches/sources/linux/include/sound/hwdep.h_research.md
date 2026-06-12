# Research: sources/linux/include/sound/hwdep.h

## Purpose
This header defines ALSA's hardware-dependent device abstraction. Hwdep devices expose card-specific file operations, ioctls, mmap, and DSP firmware load/status operations that do not fit normal PCM, control, or rawmidi interfaces.

## Important APIs/Data Structures
`struct snd_hwdep_ops` contains optional llseek, read, write, open, release, poll, ioctl, compat ioctl, mmap, DSP status, and DSP load callbacks. `struct snd_hwdep` stores card linkage, list node, device number, ID/name, interface type, OSS registration data when enabled, wait queue, private data/free hook, device node, open mutex, use count, DSP loaded bitfield, and exclusive-access flag. `snd_hwdep_new` allocates a hwdep instance for a card.

## Control Flow
A driver creates a hwdep device, fills the ops and metadata, and registers it through the ALSA card lifecycle. Userspace opens the hwdep node and file operations dispatch into the driver's callbacks. DSP firmware users can query status and submit images through the dedicated hooks.

## Dependencies
The header includes ALSA UAPI declarations from `sound/asound.h` and Linux poll support. It relies on ALSA card, list, mutex, waitqueue, device, and file/VMA types supplied by the core headers and includers.

## Integration Points
HDA verb access, legacy DSP firmware loaders, and special hardware controls use hwdep when no standard ALSA device model applies. OSS emulation fields integrate with optional OSS minor registration.

## Risks
Hwdep is intentionally low-level, so callback implementations must validate user buffers, ioctl commands, firmware image sizes, and exclusive-open state. The ABI is driver-specific and can be hard to test generically.

## Test/Build Signals
Build signals are drivers that call `snd_hwdep_new`. Runtime signals include successful device-node creation, open/release balancing, ioctl compatibility on 32-bit userspace where relevant, and successful DSP status/load workflows.
