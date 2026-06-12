# Research: sources/linux/drivers/gpu/drm/bridge/adv7511/adv7511_drv.c

## Purpose
`adv7511_drv.c` is the main I2C DRM bridge driver for ADV7511-family HDMI transmitters. It handles register maps, power, hotplug, EDID, bridge ops, infoframes, regulators, ancillary I2C clients, device-tree parsing, probe/remove, and chip matching.

## Important APIs/Data Structures
Key data includes default register arrays, fixed register patches, regmap configs, chip-info instances, bridge funcs, and I2C/OF ID tables. Important functions include power on/off helpers, IRQ/HPD processing, EDID block reads, mode programming, CSC/link configuration, bridge attach/detect/EDID/audio/CEC/infoframe ops, and `adv7511_probe()`.

## Control Flow
Probe allocates bridge state, finds downstream bridge, parses either ADV7511 parallel input config or ADV7533 DSI config, enables regulators/GPIO, creates main/EDID/packet/CEC regmaps, applies fixed patches, powers down, registers the bridge, requests IRQ, and attaches DSI when needed. Atomic enable powers on, configures CSC, programs mode, and writes infoframes; disable powers off. IRQs acknowledge HPD, EDID, DDC, and CEC events.

## Dependencies
It depends on Linux I2C, GPIO, regulators, OF, IRQ/workqueue, sound PCM feature bits, DRM bridge connector, EDID, HDMI state/helper APIs, and `adv7511.h`.

## Integration Points
Downstream bridge chains attach through DRM bridge APIs. Optional audio/CEC functions are installed through `adv7511.h` stubs or real callbacks. ADV7533 helpers handle DSI-specific parts.

## Risks
Power transitions reset registers, requiring careful regcache dirty/sync handling. EDID reads use segmented cached buffers and can fail on DDC timeouts. Probe error paths must unregister multiple ancillary I2C clients.

## Test/Build Signals
Signals include probe for all compatible strings, HPD notification, EDID reads, valid HDMI infoframes, mode clock rejection above chip limits, DSI attach for ADV7533/7535, and clean remove.
