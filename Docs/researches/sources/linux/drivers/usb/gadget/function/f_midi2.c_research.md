# Research: sources/linux/drivers/usb/gadget/function/f_midi2.c

## Purpose

`f_midi2.c` implements a USB MIDI 2.0 gadget function backed by ALSA UMP endpoints. It exposes an AudioControl interface and a MIDIStreaming interface with alternate setting 0 for mandatory MIDI 1.0 compatibility and alternate setting 1 for MIDI 2.0 UMP traffic. It also builds group terminal block descriptors, supports configfs-defined UMP endpoints/function blocks, and converts between USB MIDI 1.0 packets and UMP groups when operating in the legacy altsetting.

## Important APIs/Data Structures

- `struct f_midi2` is the top-level function object: `usb_function`, gadget/card, MIDI 1.0 USB endpoints, MIDI 1.0 cable mappings and conversion state, operation mode, queue lock, card info, configured UMP endpoints, total block count, and string tables.
- `struct f_midi2_ep` represents one UMP endpoint, with ALSA `snd_ump_endpoint`, copied endpoint info, UMP function blocks, MIDI 2.0 IN/OUT USB endpoint resources, and group-to-cable mappings for MIDI 1.0 compatibility.
- `struct f_midi2_block` represents one UMP function block and USB group terminal block, including copied block info, ALSA function block, GTB id, and string id.
- `struct f_midi2_usb_ep` and `struct f_midi2_req_ctx` manage per-USB-endpoint request pools through a bitmap of free request slots.
- `struct f_midi2_midi1_port` preserves parser state and pending raw MIDI bytes for MIDI 1.0 packetization.
- USB callbacks include `f_midi2_bind`, `f_midi2_unbind`, `f_midi2_set_alt`, `f_midi2_get_alt`, `f_midi2_setup`, `f_midi2_disable`, and `f_midi2_free`.
- Configfs option containers are supplied by `u_midi2.h`; this file implements card, endpoint, and block attributes and dynamic `ep.N`/`block.N` groups.

## Control Flow

`f_midi2_alloc_inst` creates a default configfs topology with one endpoint `ep.0` and one block `block.0`, enables UMP stream processing and static blocks, sets 32 requests of 512 bytes, and marks one MIDI 1.0 group as mandatory compatibility.

`f_midi2_alloc` verifies configfs parameters, copies endpoint and block definitions into the runtime object, assigns GTB ids, creates USB string definitions, and fills MIDI 1.0 cable-to-UMP mappings from each block's MIDI 1.0 group range. Allocation fails if there is no endpoint, no block, invalid protocol/group definitions, or no MIDI 1.0 mapping.

`f_midi2_bind` creates the ALSA card and UMP endpoints/blocks, attaches strings, assigns AudioControl and MIDIStreaming interface ids, autoconfigures MIDI 1.0 endpoints based on first block direction, autoconfigures each MIDI 2.0 endpoint pair, and creates FS/HS/SS descriptor lists. Static descriptor templates are protected by `f_midi2_desc_mutex` during bind.

`f_midi2_set_alt` selects the active operation mode. Altsetting 0 starts the MIDI 1.0 endpoint pair and stops all MIDI 2.0 endpoints. Altsetting 1 starts every MIDI 2.0 UMP endpoint pair and stops MIDI 1.0 endpoints. Request pools are allocated on start, OUT requests are queued immediately, and pending requests are dropped/freed on mode changes.

MIDI 2.0 OUT completions convert little-endian UMP words to CPU order, optionally process UMP stream discovery/config messages, deliver data to ALSA with `snd_ump_receive`, and requeue if still in MIDI 2.0 mode. MIDI 2.0 IN traffic is pulled from ALSA with `snd_ump_transmit`, converted to little endian, and queued to USB.

MIDI 1.0 OUT completions parse USB-MIDI event packets, map cable to UMP endpoint/group, convert bytes to UMP with `snd_ump_convert_to_ump`, and deliver converted data to ALSA. MIDI 1.0 IN traffic pulls UMP packets from ALSA, converts them to raw MIDI bytes, maps group to cable, packetizes bytes into USB-MIDI events, and queues IN requests.

Standard control setup handles only class-specific group terminal block descriptor reads through `USB_REQ_GET_DESCRIPTOR` for `USB_DT_CS_GR_TRM_BLOCK` altsetting 1.

## Dependencies

The file depends on ALSA core/control/UMP APIs, UMP conversion helpers, USB gadget/composite APIs, USB Audio and MIDI 2.0 descriptor definitions, USB function request helpers, kernel allocation and synchronization APIs, and `u_midi2.h` for configfs option structures and constants such as maximum endpoint/cable counts.

## Integration Points

- USB composite registration is via `DECLARE_USB_FUNCTION_INIT(midi2, f_midi2_alloc_inst, f_midi2_alloc)`.
- ALSA integration creates a sound card with one or more UMP endpoints, UMP function blocks, attached legacy rawmidi devices, and a read-only volatile `Operation Mode` control.
- Configfs integration exposes global `process_ump`, `static_block`, and `iface_name`; endpoint groups expose protocol/caps and identity fields; block groups expose group ranges, MIDI 1.0 mapping, direction, UI hint, CI/SysEx properties, active state, and name.
- Host protocol integration includes MIDI 1.0 compatibility descriptors for altsetting 0, MIDI 2.0 endpoint descriptors for altsetting 1, and dynamic group terminal block descriptors returned over control endpoint.
- UMP stream message handling replies to endpoint discovery, device info, endpoint name, product id, stream config, function block discovery, and function block names when `process_ump` is enabled.

## Risks

- Static descriptor templates are mutated during bind and require `f_midi2_desc_mutex`; missing serialization can cross-contaminate concurrent instances.
- Operation-mode transitions allocate, queue, dequeue, and free request pools. Incorrect mode checks in completion handlers can requeue requests after a mode switch.
- MIDI 1.0 compatibility depends on valid group-to-cable mappings and enforces `MAX_CABLES`. Bad configfs ranges can drop traffic or misroute groups, so `verify_parameters` is critical.
- The UMP stream request/reply path assumes request buffer size can contain generated replies and GTB descriptors; too-small buffers trigger warnings or truncated control replies.
- Direction values are reversed when creating ALSA function blocks because gadget host direction and ALSA direction differ. Direction changes are easy to get wrong.
- Configfs refuses changes when `opts->refcnt` is nonzero; relaxing that would desynchronize descriptors, ALSA card topology, and runtime mappings.

## Test/Build Signals

- Build signals: successful compile with ALSA UMP support, MIDI 2.0 descriptor definitions, and `u_midi2.h` constants/options.
- Configfs signals: default instance should contain `ep.0/block.0`; additional `ep.N` and `block.N` groups should reject invalid names, duplicate indexes, out-of-range groups, and active-instance mutation.
- Enumeration signals: host should see AudioControl plus one MIDIStreaming interface with altsetting 0 and altsetting 1, correct endpoint count, and readable group terminal block descriptors for altsetting 1.
- ALSA signals: bind should register a card with UMP endpoints, function blocks, legacy rawmidi attachments, and the `Operation Mode` control.
- Data-path signals: altsetting 0 should pass USB-MIDI 1.0 packets through UMP conversion, while altsetting 1 should pass UMP packets directly with correct endian conversion and UMP stream discovery responses.
- Error-path signals: switching altsettings, disconnecting, and unbinding should dequeue/free all endpoint requests without leaking request contexts or leaving endpoints enabled.
