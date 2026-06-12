# Research: sources/linux/drivers/gpu/drm/vboxvideo/vboxvideo_vbe.h

## Purpose
Defines VirtualBox VBE/DISPI IO ports, register indexes, interface ids, resolution limits, and HGSMI host/guest notification ports.

## Important APIs/Data Structures
- Constants include `VBE_DISPI_IOPORT_INDEX`, `VBE_DISPI_IOPORT_DATA`, `VBE_DISPI_INDEX_*`, `VBE_DISPI_ID_*`, enable flags, and `VGA_PORT_HGSMI_*` ports.

## Control Flow
- The driver writes an index port then data port to probe capabilities or program legacy display registers; HGSMI submission and IRQ clearing use the guest/host ports.

## Dependencies
- Depends on x86 IO-port access from included C files and VirtualBox emulated graphics hardware behavior.

## Integration Points
- Used by `vbox_main.c`, `vbox_mode.c`, `vbox_hgsmi.c`, `vbox_irq.c`, and `vbox_drv.h`.

## Risks
- Incorrect port or register constants can misprogram the virtual adapter or prevent HGSMI notification.

## Test/Build Signals
- Runtime signal is successful capability probing and legacy mode programming for the first CRTC.
