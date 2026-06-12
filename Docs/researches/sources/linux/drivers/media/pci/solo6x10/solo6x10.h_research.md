# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10.h

## Purpose
This is the central SOLO6x10 driver header. It defines device IDs, constants, shared data structures, inline register/IRQ helpers, subsystem lifecycle prototypes, ISR prototypes, and cross-file helper declarations.

## Important APIs and Data Structures
`struct solo_dev` is the root device object. It stores PCI/MMIO identity, chip type, channel counts, IRQ mask, V4L2 device state, optional GPIO chip, Techwell detection masks, I2C state, P2M engines, display state, encoder devices, current video standard/geometry, JPEG QP state, ALSA state, sysfs/SDRAM state, ring-thread/VOP buffers, and display VB2 state.

`struct solo_p2m_desc` and `struct solo_p2m_dev` define the DMA descriptor and per-engine synchronization state. `struct solo_vb2_buf` wraps a VB2 V4L2 buffer with a list node. `struct solo_enc_dev` is the per-channel encoder object.

Inline helpers `solo_reg_read()`, `solo_reg_write()`, `solo_irq_on()`, and `solo_irq_off()` centralize MMIO access and interrupt mask updates.

Constants define chip variants, channel limits, I2C adapter indices, P2M descriptor counts, encoder modes, custom V4L2 CIDs, OSD text size, and motion-grid size.

## Control Flow
This header has no direct runtime control flow beyond inline register and IRQ helpers. It defines the callable lifecycle graph: display, GPIO, I2C, P2M, V4L2 display, encoder core, encoder V4L2, and G.723 audio init/exit hooks, plus ISRs and shared utility functions.

## Dependencies
It depends on Linux PCI, I2C, synchronization, MMIO, atomic, V4L2, GPIO, and videobuf2 headers, and includes `solo6x10-regs.h` for register definitions.

## Integration Points
Every SOLO6x10 source file in this work item includes or depends on this header. The core driver uses the prototypes to initialize/tear down subsystems and dispatch interrupts. Shared state in `struct solo_dev` is the integration surface between P2M, I2C, Techwell, display, encoder, audio, GPIO, and motion/OSD features.

## Risks
`struct solo_dev` is broad and shared; field changes can break multiple subsystems at once. `solo_irq_on()` and `solo_irq_off()` update `irq_mask` without locking, so callers must avoid unsafe concurrent mask changes. `solo_reg_write()` performs a PCI status read after every write, likely as a posting flush; removing or changing it would affect hardware ordering. Custom V4L2 CID values must not collide with other controls.

## Test and Build Signals
Build success across all SOLO objects is the main signal for prototype/type consistency. Runtime signals include coherent subsystem init/exit ordering, correct IRQ dispatch to the declared ISRs, stable MMIO register access, and no cross-subsystem state corruption under simultaneous display, encoder, audio, GPIO, and I2C activity.
