# Research: sources/linux/drivers/usb/gadget/function/f_uac2.c

## Purpose
`f_uac2.c` implements the configfs USB Audio Class 2.0 gadget function. It builds a UAC2 topology with independent clock sources for capture and playback, optional feature units, dynamic FS/HS/SS descriptors, adaptive or asynchronous capture synchronization, and a `u_audio` ALSA-backed streaming engine.

## Important APIs/data structures
`struct f_uac2` embeds `struct g_audio`, tracks AC/AS interfaces and alternate settings, stores EP0 setup state, owns an optional interrupt endpoint, and records the current clock ID during sample-rate SET_CUR handling. Descriptor state includes the IAD, AC header, clock source descriptors, UAC2 terminal descriptors, dynamically allocated feature units, AS headers, format descriptors, isochronous endpoints, feedback endpoint descriptors, interrupt endpoint descriptors, and SuperSpeed companions. Control payload helpers include `cntrl_cur_lay2`, `cntrl_range_lay2`, `cntrl_cur_lay3`, and UAC2 sample-rate range structures.

## Control flow
`afunc_alloc_inst()` creates defaults and configfs attributes; `afunc_alloc()` binds the USB function callbacks. `afunc_bind()` validates options, attaches strings, allocates feature units, patches descriptors, assigns interface IDs, configures sync type and optional feedback endpoint, calculates packet sizes and bIntervals with `set_ep_max_packet_size_bint()`, autoconfigures endpoints, assigns speed-specific descriptor lists, fills `g_audio.params`, and calls `g_audio_setup()`. `afunc_set_alt()` restarts the interrupt endpoint on AC alt 0 and starts/stops capture or playback for AS alt 1/0. `afunc_setup()` accepts class interface requests, dispatching GET CUR/RANGE to `in_rq_cur()` and `in_rq_range()`, and SET CUR to either clock-rate completion or feature-unit completion.

## Dependencies
The file depends on USB Audio Class 2 descriptor definitions, the composite gadget framework, `u_audio.h`, `u_uac2.h`, configfs, and core USB endpoint helpers. It uses `num_channels()`, `g_audio_setup()/cleanup()`, `u_audio_*_srate()`, `u_audio_get/set_mute()`, `u_audio_get/set_volume()`, `usb_ep_autoconfig()`, `usb_assign_descriptors()`, and `config_ep_by_speed()`.

## Integration points
It registers the `uac2` USB function for configfs gadgets. Its configfs attributes expose channel masks, sample rates, sample sizes, HS/SS bInterval choices, capture sync mode, request counts, feedback maximum, feature-unit flags, volume ranges, terminal types, and strings. Audio streaming and controls integrate through `g_audio`, while host-visible clock and feature-unit controls map to ALSA-side sample-rate, mute, and volume state.

## Risks
The descriptor objects and feature-unit pointers are file-static and patched per bind, which is risky for multiple concurrent instances. Several error returns after packet-size setup return directly instead of using the feature-unit cleanup path, which can leak dynamic descriptors on partial bind failure. Rate-list configfs parsing lacks an explicit `UAC_MAX_RATES` bound in the loop. Bandwidth sizing can clamp packets when requested audio parameters exceed endpoint limits, producing a warning but still allowing possible data loss. The code has a visibly misindented assignment to `agdev->notify`, worth checking in style or static-analysis gates.

## Test/build signals
Build coverage should include the UAC2 configfs function. Runtime signals include descriptor enumeration at FS/HS/SS/SSP, correct IAD interface counts when capture or playback is disabled, successful creation of `UAC2 PCM`, host GET_RANGE for clock rates, SET_CUR sample-rate changes, mute/volume controls, altsetting stream transitions, and feedback endpoint behavior when `c_sync` is `async`.
