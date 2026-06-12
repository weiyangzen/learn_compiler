# Research: sources/linux/include/sound/control.h

## Purpose
This header defines ALSA kernel control-element infrastructure. It provides kcontrol callback types, control templates and instances, control file/event structures, ioctl/layer registration hooks, lookup and notification APIs, virtual master helpers, LED-layer access, and jack-control helpers.

## Important APIs/Data Structures
Callback typedefs cover info/get/put and TLV read/write/control operations. `struct snd_kcontrol_new` is the static template used to create controls; `struct snd_kcontrol` is the live list node with ID, callbacks, TLV data, private data/free callback, and per-element volatile metadata. `struct snd_ctl_file` tracks an open control file, preferred subdevices, wait queue, async notification, and pending events. `struct snd_ctl_layer_ops` lets layers observe register/disconnect/notify events. APIs create, add, remove, replace, rename, activate, find, notify, and create the control device; register ioctl hooks; request/register/disconnect layers; create common boolean/enum info; manage virtual master/follower controls; and create/report jack controls.

## Control Flow
Drivers declare `snd_kcontrol_new` templates, create controls with `snd_ctl_new1()`, and add them to a card with `snd_ctl_add()`. Userspace reads/writes controls through the control device, which calls info/get/put/TLV callbacks and queues events to subscribed `snd_ctl_file` readers through `snd_ctl_notify()`. Virtual master controls aggregate follower controls and can synchronize hooks. Jack helpers create boolean controls and report state changes.

## Dependencies
The header includes wait queues, nospec helpers, and ALSA ABI definitions from `sound/asound.h`. It references ALSA card and async structures from `sound/core.h` through forward declarations and include ordering.

## Integration Points
Controls are a core ALSA integration point for codec mixers, PCM switches, jack state, compressed offload controls, and optional control layers such as LED triggers. `struct snd_card` from `core.h` owns the control lists and locks that these APIs operate on.

## Risks
Control IDs combine numid, interface, device, subdevice, name, and index; lookup or replacement bugs can affect the wrong element. Multi-element controls require correct offset calculation, and the header uses `array_index_nospec()` to limit speculative out-of-range access. Virtual master followers must have compatible info callbacks, but that is caller responsibility. Debug validation can be skipped depending on `CONFIG_SND_CTL_DEBUG`.

## Test/Build Signals
Build signals include normal, compat-ioctl, LED-layer, and debug-control configurations. Runtime signals include controls visible through ALSA control APIs, events delivered to subscribers, safe add/remove/replace/rename behavior, virtual master volume affecting followers, and jack reports changing the expected control state.

