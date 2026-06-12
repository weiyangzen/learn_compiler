# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.h

## Purpose
`mdp4_kms.h` is the shared private header for the MDP4 display implementation. It defines the KMS object, register helpers, flush/IRQ mapping helpers, capability helpers, and cross-file function declarations.

## Important APIs/Data Structures
`struct mdp4_kms` embeds `struct mdp_kms` and stores DRM device, hardware revision, MMIO base, regulator/clocks, error IRQ handler, runtime-PM state, and blank cursor BO/IOVA. Inline helpers include `mdp4_write()`, `mdp4_read()`, `pipe2flush()`, `ovlp2flush()`, `dma2irq()`, `dma2err()`, `mixercfg()`, and `mdp4_pipe_caps()`.

## Control Flow
The header itself only provides inline mapping logic. KMS code uses register helpers everywhere; CRTC/plane code use flush and mixer helpers; IRQ code uses DMA-to-IRQ mappings; modeset init uses function declarations for planes, CRTCs, encoders, and LVDS clock setup.

## Dependencies
It includes DRM panel support, MSM driver/KMS headers, MDP common KMS support, and generated `mdp4.xml.h` register definitions.

## Integration Points
All MDP4 implementation files in this work item include this header. It is the private ABI among KMS root, CRTC, plane, encoder, IRQ, and LVDS PLL code.

## Risks
Most helpers return zero for invalid enum values, which can silently skip flush or IRQ programming. `mixercfg()` warns on invalid pipes but still returns a value. `dma2err()` has no DMA_S underrun mapping. The header stub for DSI returns `-ENODEV` when DSI support is not built.

## Test/Build Signals
Compile success validates generated register macros and enum names. Runtime validation includes correct flush bits for each pipe/overlay, correct vblank IRQ masks per CRTC, and matching pipe capabilities reflected in plane format/scaling support.
