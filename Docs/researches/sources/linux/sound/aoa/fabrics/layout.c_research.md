# Research: sources/linux/sound/aoa/fabrics/layout.c

## Purpose
Implements the AOA layout-id fabric that maps Apple device-tree layout IDs and device IDs to codec connections, GPIO runtimes, ALSA controls, and soundbus attachment.

## Important APIs/Data Structures
Important structures include `codec_connection`, `codec_connect_info`, `layout`, `layout_dev`, and `aoa_fabric layout_fabric`. Key functions include layout lookup, `layout_found_codec()`, `layout_remove_codec()`, `layout_notify()`, `layout_attached_codec()`, soundbus probe/remove, and suspend/resume callbacks.

## Control Flow
Soundbus probe reads layout/device IDs, selects a layout table entry, initializes GPIO backend/runtime, registers the fabric, and later attaches matching codecs. Codec attach validates usable codec info, assigns soundbus/gpio/connection masks, adds ALSA controls for mute/detect choices, and reacts to GPIO notifications by muting or routing outputs.

## Dependencies
Depends on AOA core/fabric APIs, soundbus driver APIs, codec-info contracts, GPIO backends, Open Firmware layout properties, ALSA controls, and PM operations.

## Integration Points
This is the main assembly point for AOA: it binds soundbus devices to codecs from `codecs/`, GPIO methods from `core/`, and the ALSA card from the AOA core.

## Risks
Large static layout tables encode hardware-specific routing; incorrect IDs or connection masks can break audio on specific Apple models. Notification-driven routing must coordinate with user-selected detect policy and codec capabilities.

## Test/Build Signals
Runtime signals include module aliases matching layout/device IDs, soundbus probe success, fabric registration, codec attach logs, ALSA detect controls, jack notification behavior, and suspend/resume preserving routing.
