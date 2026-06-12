# Research: sources/linux/drivers/gpu/drm/sti/sti_hdmi.h

## Purpose
`sti_hdmi.h` defines shared HDMI state and PHY/audio contracts used by the main HDMI driver and its PHY implementation.

## Important APIs/Data Structures
It declares HDMI status register offsets/bits, `struct hdmi_phy_ops`, `struct hdmi_audio_params`, `struct sti_hdmi`, `struct hdmi_phy_config`, and MMIO helpers `hdmi_read()`/`hdmi_write()`. `struct sti_hdmi` stores device/DRM state, mode, register bases, clocks, IRQ state, PHY ops, HPD and waitqueue state, reset, DDC adapter, colorspace, audio codec device, connector, CEC notifier, and bridge.

## Control Flow
The header has no executable flow. It defines data used by HDMI probe/bind/enable and by the TX3G4C28 PHY start/stop code.

## Dependencies
It includes Linux HDMI/platform headers, CEC notifier types, and DRM bridge/mode/property types.

## Integration Points
`sti_hdmi.c` owns `struct sti_hdmi` allocation and MMIO helper definitions. `sti_hdmi_tx3g4c28phy.c` uses the same structure to read mode clocks, wait for PLL lock events, and program serializer registers.

## Risks
The PHY ops contract assumes the main HDMI driver has initialized mode, waitqueue, IRQ handling, and register mapping before calling `start()` or `stop()`. Audio state is shared between DRM bridge enable and HDMI codec callbacks.

## Test/Build Signals
Compile signals are shared type consistency between HDMI core and PHY. Runtime signals are correct PHY operation dispatch, valid HPD/status bit reads, and audio/CEC connector state updates.
