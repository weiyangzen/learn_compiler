# Research: sources/linux/drivers/gpu/drm/vc4/vc4_vec.c

## Purpose
Implements the VC4 VEC analog TV encoder for PAL, NTSC, SECAM, monochrome, and legacy TV mode selection. It binds as a component in the VC4 DRM device and exposes a composite connector backed by a TVDAC encoder.

## Important APIs/Data Structures
`struct vc4_vec` stores the VC4 encoder wrapper, connector, register base, clock, variant DAC configuration, debugfs regset, and legacy TV mode property. `struct vc4_vec_tv_mode` maps DRM TV mode plus expected htotal to VEC register values and custom subcarrier frequencies.

## Control Flow
Probe registers a component. Bind creates TV properties, maps registers, gets the clock, enables runtime PM, initializes encoder and connector, and stores driver data. Atomic enable selects the TV mode from connector state and adjusted timing, powers the block, sets the 108 MHz clock, resets VEC/WSE, writes mode and DAC registers, then enables output. Disable powers down the DAC and clock.

## Dependencies
Uses DRM atomic connector/encoder helpers, TV properties, debugfs regsets, component framework, clocks, runtime PM, OF match data, and VC4 register mapping helpers.

## Integration Points
The file plugs into the VC4 component master and DRM mode config. Connector state `tv.mode` and the legacy `mode` property drive the same hardware mode table. Debugfs exposes `vec_regs`.

## Risks
Mode validation is tied to 858/864 htotal SDTV timings and strict sync constraints. Clock sharing with HDMI is explicitly handled at enable time. Register access macros fail KUnit tests if hardware access occurs during unit tests.

## Test/Build Signals
Build depends on VC4 DRM, component framework, and DRM TV helpers. Runtime validation should cover all TV modes, interlaced/progressive variants, mode rejection, PM enable/disable balance, and debugfs register exposure.
