# Research: sources/linux/sound/hda/common/hwdep.c

## Purpose
`hwdep.c` creates the ALSA hwdep interface for HD-audio codecs. It exposes privileged ioctl access for raw codec verb execution and widget capability inspection, mainly for diagnostics and low-level codec tools.

## Important APIs/data structures
- `verb_write_ioctl()` reads a packed verb from userspace, executes it through `snd_hda_codec_read()`, and writes back the response.
- `get_wcap_ioctl()` returns cached widget capability bits for a requested NID, using `array_index_nospec()` after range validation.
- `hda_hwdep_ioctl()` handles `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, and `HDA_IOCTL_GET_WCAP`.
- `hda_hwdep_open()` requires `CAP_SYS_RAWIO`.
- `snd_hda_create_hwdep()` allocates and initializes `struct snd_hwdep` for one codec.

## Control flow
During codec initialization, `codec.c` calls `snd_hda_create_hwdep()`. The created device is exclusive, stores the codec in `private_data`, and installs open/ioctl handlers. Userspace must open the device with raw I/O capability, then issue supported ioctls. Compat builds route 32-bit ioctl calls through `hda_hwdep_ioctl_compat()`.

## Dependencies
The file depends on Linux userspace access, compat, nospec, capabilities, ALSA hwdep/core/minor support, public HDA codec/hwdep headers, and local `hda_local.h` for sysfs attribute groups.

## Integration points
- Codec initialization calls `snd_hda_create_hwdep()`.
- The hwdep device uses `snd_hda_dev_attr_groups` for sysfs and stores the codec as driver data on the hwdep device.
- Raw verbs go through normal codec command transport, so controller fallback and PM behavior still apply.

## Risks
- Raw verb access can alter hardware state; access is restricted to `CAP_SYS_RAWIO` but remains powerful.
- `verb_write_ioctl()` derives NID, verb, and parameter from a packed userspace value; malformed inputs can still send valid but harmful codec commands.
- Widget caps are cached; `GET_WCAP` does not reread hardware and may differ after dynamic widget refresh unless caches are updated.
- The nospec barrier in `get_wcap_ioctl()` is important because userspace controls the NID index.

## Test/build signals
- Build requires `CONFIG_SND_HDA_HWDEP` to call this implementation rather than the stub in `hda_local.h`.
- Runtime signals include `/dev/snd/hwC*D*` or equivalent hwdep node creation, `HDA_IOCTL_PVERSION` returning `HDA_HWDEP_VERSION`, raw verb read/write behavior for privileged users, and denied open for unprivileged users.
