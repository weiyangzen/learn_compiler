# Research: sources/linux/drivers/gpu/drm/vc4/vc4_txp.c

## Purpose
Implements the VC4 TXP/MOP writeback output path. It exposes a virtual CRTC/encoder/writeback connector that captures HVS output into a framebuffer through TXP registers, supports multiple SoC variants, and signals writeback completion from an interrupt.

## Important APIs/Data Structures
- TXP register macros: `TXP_DST_PTR`, `TXP_DST_PITCH`, `TXP_DIM`, `TXP_DST_CTRL`, `TXP_PROGRESS`, and high-address registers.
- `struct vc4_txp`: embeds `vc4_crtc`, variant data, platform device, encoder, writeback connector, and register base.
- Format maps `drm_fmts[]` and `txp_fmts[]`: accepted DRM formats and hardware format values.
- Connector hooks: mode enumeration/validation, atomic check, and atomic commit.
- Encoder/CRTC hooks: disable, vblank stubs, HVS atomic check/enable/disable, and writeback interrupt handler.
- Variant data: `bcm2712_mop_data`, `bcm2712_moplet_data`, and `bcm2835_txp_data`.

## Control Flow
Bind allocates `vc4_txp`, maps registers, initializes the VC4 CRTC, encoder, writeback connector, and IRQ. Atomic check accepts only framebuffer sizes matching the CRTC mode, supported formats, and 16-byte pitch alignment, then marks the CRTC state as TXP-armed. Atomic commit computes the destination DMA address, writes low/high address, pitch, dimensions, format/control bits, starts capture with `TXP_GO`, and queues the DRM writeback job. The interrupt disables TXP interrupt generation, handles vblank, and signals writeback completion. Disable aborts busy TXP output and powers down older hardware.

## Dependencies
- DRM atomic, writeback, connector, framebuffer, vblank, and GEM DMA helpers.
- Local `vc4_drv.h` for CRTC/encoder integration and HVS helpers.
- `vc4_regs.h` for field packing and debugfs register macros.
- Platform/component framework, IRQs, OF match data, and MMIO access.

## Integration Points
- HVS atomic helpers drive the actual composition source for the writeback output.
- DRM writeback framework owns writeback jobs and completion signaling.
- Device-tree compatible strings select TXP/MOP variant behavior such as high address support and size-minus-one dimensions.
- Debugfs exposes TXP register snapshots through `vc4_crtc` regset state.

## Risks
- Address-width and dimension programming differ between BCM2835 TXP and BCM2712 MOP/MOPLET variants.
- Interrupt handling assumes the IRQ lifetime is tied to the device and directly accesses registers.
- Format arrays must remain index-aligned; an index mismatch writes the wrong hardware format.
- The listed source snapshot shows an apparent extra brace in `bcm2712_mop_data`, so compilation should be checked.

## Test/Build Signals
- Build validates DRM writeback, component binding, OF match data, and format tables.
- Runtime signals include successful writeback jobs, IRQ completion, invalid-format/size/pitch rejection, and no lingering `TXP_BUSY` after disable/abort.
