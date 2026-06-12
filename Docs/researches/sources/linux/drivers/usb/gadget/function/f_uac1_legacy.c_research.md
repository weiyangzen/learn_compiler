# Research: sources/linux/drivers/usb/gadget/function/f_uac1_legacy.c

## Purpose
`f_uac1_legacy.c` implements the older USB Audio Class 1.0 gadget function named `uac1_legacy`. Unlike the newer `f_uac1.c`, it uses the legacy `gaudio` path from `u_uac1_legacy.h`, exposes a simpler playback-oriented topology, and manually buffers OUT isochronous audio into a workqueue-driven playback path.

## Important APIs/data structures
`struct f_audio` embeds `struct gaudio`, stores AC/AS interface numbers and alternate settings, owns the OUT endpoint, and manages a spinlock-protected playback queue of `struct f_audio_buf`. It also keeps a list of `struct usb_audio_control_selector` entries for feature-unit controls. Static descriptors define a single AC interface, one AS interface with alt 0/1, one input terminal, one output terminal, a mute/volume feature unit, and one adaptive isochronous OUT endpoint. Configfs options include request buffer size, request count, aggregate audio buffer size, and legacy file names.

## Control flow
`f_audio_alloc_inst()` initializes defaults, while `f_audio_alloc()` initializes queues, work, callbacks, and static control selectors. `f_audio_bind()` sets up the legacy ALSA card with `gaudio_setup()`, attaches strings, patches sample rate/channel descriptors from `u_audio_get_playback_*()`, assigns interfaces, autoconfigures the OUT endpoint, and assigns descriptors. `f_audio_set_alt()` enables alt 1 by configuring and enabling the OUT endpoint, allocating an aggregate copy buffer, and queueing `req_count` USB requests. Completed OUT requests are appended into the aggregate buffer by `f_audio_out_ep_complete()` and processed by `f_audio_playback_work()` through `u_audio_playback()`.

## Dependencies
The file depends on the composite gadget framework, USB Audio Class 1 descriptor definitions through the legacy header, list/spinlock/workqueue primitives, and the legacy `gaudio` helper functions. It does not use the modern `g_audio` parameterized setup path.

## Integration points
It registers the configfs function name `uac1_legacy`. Host feature-unit GET/SET requests are served through `audio_get_intf_req()` and `audio_set_intf_req()`, backed by static in-memory `generic_get_cmd()`/`generic_set_cmd()` state. Streaming integrates with the legacy ALSA device files configured in `f_uac1_legacy_opts`.

## Risks
The implementation is limited and comments note playback-only support. `f_audio_disable()` is empty, so endpoint/request cleanup is mostly tied to altsetting behavior and unbind. `UAC1_STR_ATTRIBUTE` appears to invert the `kstrndup()` success check, returning `-ENOMEM` when allocation succeeds and then storing a null pointer path only when allocation fails. Request and aggregate buffer sizing are configfs-controlled and need runtime validation through endpoint behavior. The control model stores generic data in static controls, which can be problematic with multiple instances.

## Test/build signals
Build coverage should include the legacy UAC1 configfs function. Runtime signals are successful creation of `functions/uac1_legacy.*`, descriptor enumeration with one AudioStreaming OUT endpoint, host SET_INTERFACE alt 1 queueing the expected number of requests, audio buffers reaching `u_audio_playback()`, and EP0 mute/volume GET/SET requests updating `generic_*` control state.
