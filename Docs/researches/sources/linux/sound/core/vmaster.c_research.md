# Research: sources/linux/sound/core/vmaster.c

## Purpose

`vmaster.c` implements ALSA virtual master controls. A virtual master is a synthetic mixer control that attenuates or gates a set of existing follower controls while preserving each follower's own stored value. It lets drivers expose one master volume or switch across multiple hardware controls.

## Important APIs/Data Structures

- `struct link_master` holds the follower list, master value, shared control type/range, optional TLV data, and optional change hook.
- `struct link_follower` stores a copied original `snd_kcontrol`, cached follower values, type/range info, flags, and a pointer back to the real kcontrol.
- Exported APIs include `_snd_ctl_add_follower()`, `snd_ctl_add_followers()`, `snd_ctl_make_virtual_master()`, `snd_ctl_add_vmaster_hook()`, `snd_ctl_sync_vmaster()`, and `snd_ctl_apply_vmaster_followers()`.
- Follower callbacks override `info`, `get`, `put`, optional TLV callback, and private free while preserving the original callbacks in `follower->follower`.

## Control Flow

`snd_ctl_make_virtual_master()` creates a mono mixer kcontrol with master callbacks and optional read-only TLV metadata. Followers are added with `_snd_ctl_add_follower()`, which copies the original control, installs wrapper callbacks on the real kcontrol, and links it under the master.

Initialization is lazy. `master_init()` initializes from the first follower by querying follower info, reading current follower values, copying type and range, forcing master count to one, and setting the master value to the maximum range value. Follower get returns cached values. Follower put validates range, updates the cache, applies the current master attenuation/gate to the submitted value, and calls the original put callback.

When the master value changes, `master_put()` validates it, uses `sync_followers()` to read follower values under the old master value and write them under the new master value, then invokes the optional hook. `master_free()` restores all follower kcontrols from their saved copies before freeing link records.

## Dependencies

- ALSA control core from `<sound/control.h>`, core allocation helpers, and TLV constants from `<sound/tlv.h>`.
- Follower controls must provide compatible info/get/put callbacks and use integer or boolean values with at most two channels.
- The macros or wrappers around `_snd_ctl_add_follower()` are declared in ALSA control headers outside this file.

## Integration Points

- Sound drivers create a virtual master control, add it to a card, then attach hardware mixer controls as followers.
- Follower controls remain visible but their writes are filtered through the virtual master.
- Hooks let drivers synchronize external amplifier or codec state when the master changes.
- `snd_ctl_apply_vmaster_followers()` allows drivers to inspect or modify every follower while preserving access to both wrapper and original controls.

## Risks

- The code assumes all followers have compatible type and value ranges; it documents that callers must ensure this.
- Integer volume handling assumes the follower maximum corresponds to 0 dB and the master only attenuates, not boosts.
- Follower controls with more than two channels or non-boolean/non-integer types are rejected during initialization.
- Restoring original kcontrols in `master_free()` must preserve the current list linkage; mistakes would corrupt ALSA control lists.
- Cached follower values can become stale if hardware or another path changes the original control without going through the wrapper; `SND_CTL_FOLLOWER_NEED_UPDATE` helps force refresh.

## Test/Build Signals

- Build validation depends on `CONFIG_SND_VMASTER` users and ALSA control API definitions.
- Tests should create a master, add boolean and integer followers, verify get/put behavior, and confirm follower writes are attenuated or gated by the master.
- Boundary tests should cover min/max ranges, no followers, invalid follower info, hook invocation, TLV exposure, and freeing/restoring followers.
