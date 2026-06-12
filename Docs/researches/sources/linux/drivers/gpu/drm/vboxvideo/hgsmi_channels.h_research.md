# Research: sources/linux/drivers/gpu/drm/vboxvideo/hgsmi_channels.h

## Purpose
Defines numeric HGSMI channel identifiers used by the VirtualBox guest graphics protocol.

## Important APIs/Data Structures
- Constants include reserved, setup/configuration, VBVA graphics, seamless modes, OpenGL, and string-mapped channel ranges.

## Control Flow
- Command allocation passes a channel id and channel-specific command id into HGSMI buffer headers so the host routes the payload.

## Dependencies
- Protocol consumers include `hgsmi_base.c`, `modesetting.c`, and `vbva_base.c`.

## Integration Points
- Used wherever `hgsmi_buffer_alloc()` prepares a guest-to-host command.

## Risks
- Changing channel ids would break host command routing.

## Test/Build Signals
- Build signal is inclusion by all HGSMI command producers; runtime signal is host acceptance of commands on the expected channels.
