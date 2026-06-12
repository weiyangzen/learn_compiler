# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_drv.h

## Purpose
Central internal header for the VirtualBox DRM driver, defining private device structures, object wrappers, constants, prototypes, and IO-port helper.

## Important APIs/Data Structures
- `struct vbox_private` holds DRM device, guest heap, VBVA buffers, gen_pool, mode hints, VRAM sizes, hotplug work, input mapping, and cursor data.
- `struct vbox_connector`, `struct vbox_crtc`, and `struct vbox_encoder` wrap DRM KMS objects with VirtualBox-specific state.
- Prototypes declare hardware, mode, IRQ, memory-management, capability, and HGSMI buffer helpers.
- `vbox_write_ioport()` writes VBE index/data ports.

## Control Flow
- All driver translation units include this header to share the private device model and conversion macros.

## Dependencies
- Depends on Linux genalloc, IO helpers, DRM encoder/GEM/VRAM helpers, VBVA protocol headers, and HGSMI setup definitions.

## Integration Points
- Links the PCI probe state to modesetting, memory, IRQ, HGSMI, and VBVA modules.

## Risks
- `vbox_private` embeds `drm_device` first, so object allocation and `to_vbox_dev()` assumptions depend on layout.
- VRAM layout macros derive guest heap positions from `full_vram_size`; incorrect values corrupt shared command memory.

## Test/Build Signals
- Build signal is successful shared type/prototype resolution across the vboxvideo objects.
