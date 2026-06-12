# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga_reg.h

## Purpose
This header defines the base VMware SVGA II virtual hardware register, FIFO, command, memory, cursor, screen, overlay, capability, and sizing ABI used below the SVGA3D layer.

## Important APIs/data structures
- Register constants enumerate SVGA device registers, port offsets, IDs, capabilities, IRQ flags, guest driver IDs, dirty tracking modes, and FIFO registers.
- Guest memory structures include `SVGAGuestMemDescriptor`, `SVGAGuestPtr`, `SVGAGuestImage`, GMR identifiers, and command-buffer headers.
- FIFO command IDs and payloads cover update, rect copy, cursor definition, fence, escape, screen define/destroy, GMR framebuffer blits, annotations, and GMR2 mapping.
- Display and overlay structures include `SVGADisplayTopology`, `SVGAScreenObject`, `SVGAOverlayUnit`, and video register IDs.
- Size macros define default and maximum VRAM, FIFO, and graphics memory ranges.

## Control flow
There is no executable flow. Driver code reads and writes indexed SVGA registers, maps FIFO memory, emits FIFO command payloads, and interprets capability bits using the constants and packed structs defined here.

## Dependencies
The header includes `vm_basic_types.h` for fixed-width aliases, physical addresses, page numbers, and size macros. SVGA3D command headers depend on this file for guest pointers, MOB IDs, rectangles, and base capabilities.

## Integration points
vmwgfx register access, IRQ handling, FIFO command submission, cursor handling, screen object management, GMR/MOB memory, overlay, and escape paths all use these definitions. `svga3d_reg.h` includes this header as the base SVGA layer.

## Risks
Register numbers, FIFO command IDs, and packed struct layouts are host/guest ABI. Some structures contain volatile fields shared with the device. Flexible command payloads require strict bounds checking against maximum command sizes. Capability bits must gate later command use correctly.

## Test/build signals
Build signals are successful compilation of vmwgfx low-level register and FIFO code. Runtime signals include correct SVGA ID negotiation, capability reads, FIFO initialization, IRQ delivery, fence completion, cursor updates, screen object operations, and GMR/GMR2 memory commands.
