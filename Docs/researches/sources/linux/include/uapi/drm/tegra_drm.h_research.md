# Research: sources/linux/include/uapi/drm/tegra_drm.h

## Purpose
This header defines NVIDIA Tegra DRM UAPI in two generations: a legacy staging interface and a newer channel/syncpoint interface. It covers GEM creation/mapping, tiling/flags, syncpoint operations, channel open/close, command submission, relocations, and syncobj-based job synchronization.

## Important APIs/Data Structures
Legacy GEM uses `drm_tegra_gem_create`, `gem_mmap`, tiling setters/getters, and flags setters/getters. Legacy synchronization and submission use `drm_tegra_syncpt_read`, `syncpt_incr`, `syncpt_wait`, `open_channel`, `get_syncpt`, `get_syncpt_base`, `cmdbuf`, `reloc`, `waitchk`, and `submit`. Newer channel APIs use `drm_tegra_channel_open`, `channel_map`, `channel_unmap`, `submit_buf`, `submit_cmd`, `submit_syncpt`, and `channel_submit`. New syncpoint allocation/waiting uses `drm_tegra_syncpoint_allocate`, `syncpoint_free`, and `syncpoint_wait`.

## Control Flow
Legacy userspace creates GEM buffers, opens a hardware channel, obtains syncpoints and wait bases, submits command buffers with relocations and wait checks, and waits on returned syncpoint thresholds. New userspace opens a channel for a Host1x class, maps GEM handles into that channel with read/write access flags, submits gather data and commands using mapped buffer identifiers, optionally waits/signals DRM syncobjs, receives a syncpoint completion value, and later unmaps and closes the channel.

## Dependencies
The header includes `drm.h` and depends on DRM ioctl encoding, GEM handles, Host1x command stream concepts, syncpoints, syncobjs, and Linux fixed-width UAPI types. It uses `__u64` pointers for arrays and user gather data, preserving userspace/kernel compatibility.

## Integration Points
This ABI integrates with Tegra Host1x engines, DRM GEM memory, userspace command emitters, display/compute/media clients, and DRM syncobj synchronization. Tiling and bottom-up flags are visible to buffer allocation and scanout users. Channel capabilities report cache coherency and engine hardware version to runtime libraries.

## Risks
Legacy comments identify the first interface as staging-only, so userspace must distinguish it from the newer channel API. Relocation patching and gather execution require careful validation of mapping identifiers, offsets, shifts, and sector-layout flags. Syncpoint waits can hang or timeout if increments are misdeclared. Reserved fields and padding must be zeroed, and array counts must match user pointers.

## Test/Build Signals
Useful signals include UAPI header compilation, ioctl-number stability, legacy and new userspace build coverage, GEM create/mmap tests, tiling/flag round trips, syncpoint allocate/wait/free tests, channel map/unmap lifecycle tests, command submission with syncobj in/out, relocation validation, and timeout behavior for bad syncpoint thresholds.
