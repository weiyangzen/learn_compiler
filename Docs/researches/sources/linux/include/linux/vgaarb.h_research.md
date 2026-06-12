# Research: sources/linux/include/linux/vgaarb.h

## Purpose
Defines the VGA arbiter API for coordinating legacy VGA I/O and memory resource ownership among PCI VGA devices. It prevents conflicting access to shared legacy VGA ranges.

## Important APIs/Data Structures
Exports resource masks `VGA_RSRC_*`, functions to set legacy decoding, acquire and release resources, get/set the default VGA device, remove vgacon, and register/unregister clients through inline wrappers. Disabled stubs mostly no-op or return success/defaults.

## Control Flow
A VGA-capable driver registers interest, acquires legacy I/O or memory resources before touching them, releases them afterward, and updates decoding state as devices are enabled or disabled. The arbiter tracks the default device for console ownership.

## Dependencies
Includes `video/vga.h` and forward-declares `pci_dev`. It depends on PCI, vgacon, and VGA arbiter implementation when enabled.

## Integration Points
Used by GPU, framebuffer, DRM, and console code that may access legacy VGA ports or memory on systems with multiple VGA devices.

## Risks
Accessing legacy ranges without arbitration can conflict with another GPU or console. Disabled stubs assume no arbitration is needed, which is safe only for configurations without competing VGA devices. Interruptible acquisition paths must handle failure.

## Test/Build Signals
Build signals are VGA arbiter enabled and disabled builds. Runtime validation includes multi-GPU systems, default VGA device changes, vgacon removal, legacy decode toggling, and interruptible versus uninterruptible resource acquisition.
