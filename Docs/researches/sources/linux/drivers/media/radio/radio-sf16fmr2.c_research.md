# Research: sources/linux/drivers/media/radio/radio-sf16fmr2.c

## Purpose
`radio-sf16fmr2.c` supports MediaForte SF16-FMR2 and SF16-FMD2 FM radio cards. It uses the generic `snd_tea575x` tuner helper for V4L2 radio behavior and adds optional hardware volume/balance support for FMR2.

## Important APIs/Data Structures
`struct fmr2` contains I/O base, `v4l2_device`, embedded `snd_tea575x`, optional volume and balance controls, and an FMD2 flag. `fmr2_tea_ops` maps TEA575x pin operations to the card register. `tc9154a_set_attenuation()` programs the PT2254A/TC9154A 18-bit volume shift register.

## Control Flow
Init registers both a PnP driver for FMD2 and an ISA driver for FMR2. Probe prevents duplicate I/O registrations, claims the region, registers V4L2, initializes `snd_tea575x`, and stores the card. During TEA helper init, `fmr2_tea_ext_init()` detects optional volume hardware and creates volume/balance controls. Control writes calculate left/right attenuation and shift both channels into the volume chip.

## Dependencies
The file depends on ISA, PnP, port I/O, delays, V4L2 device support through `snd_tea575x`, and `media/drv-intf/tea575x.h`.

## Integration Points
The TEA575x helper owns the video node, core tuner ioctls, mute behavior, and common V4L2 controls. This driver supplies pin transport, card naming, bus info, and optional audio controls.

## Risks
`num_fmr2_cards` is global and used for radio number indexing. The PnP path assumes a valid port resource. Volume control presence is detected from a port bit and absent on FMD2. Failed `snd_tea575x_init()` releases the region but does not unregister V4L2 in that local error path, so cleanup ordering deserves attention.

## Test/Build Signals
Build requires ISA/PNP and TEA575x support. Runtime checks include detection at `0x384` or PnP `MFRad13`, TEA575x probe success, optional volume/balance controls on FMR2, correct `/dev/radioX`, and clean unregister via both ISA and PnP remove paths.
