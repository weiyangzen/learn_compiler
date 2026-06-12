# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/disp.c

## Purpose

This file owns NV04 display backend creation, initialization, finalization, and destruction. It allocates `struct nv04_display`, creates CRTCs/connectors/encoders from the VBIOS DCB table, manages flip events, saves/restores display state, and handles suspend/resume pinning for scanout and cursor buffers.

## Important APIs/Data Structures

- `nv04_display_create()` is the backend setup entry point.
- `nv04_encoder_get_connector()` finds the connector currently attached to a Nouveau encoder.
- `nv04_display_init()` saves current CRTC/encoder state, enables flip events, and on resume repins framebuffer/cursor BOs and restores modes.
- `nv04_display_fini()` blocks flip events, disables vblank interrupts, cancels HPD work when appropriate, and unpins scanout/cursor BOs on suspend.
- `nv04_display_destroy()` restores saved state, restores VGA fonts, destroys the flip event, and frees display private data.

## Control Flow

Creation allocates display private data, installs backend callbacks in `nouveau_display(dev)`, disables atomic driver features for pre-NV50 hardware, creates a flip-completion event if a channel exists, saves VGA fonts, creates one or two CRTCs, walks DCB outputs to create connectors and matching DAC/DFP/TV encoders, removes connector objects without encoders, assigns I2C buses to encoders, saves initial state, and initializes overlay support. Init and fini then run during device resume/runtime transitions. Destroy restores encoders and CRTCs before freeing resources.

## Dependencies

The file depends on DRM CRTC helper infrastructure, Nouveau display, connector, encoder, BO/GEM/channel code, VBIOS DCB data, NVKM I2C buses, NVIF events, and the local NV04 CRTC/DAC/DFP/TV/overlay creation functions.

## Integration Points

This file is the central integration point for all `dispnv04` display pieces. It is called by the broader Nouveau display setup, and it connects DCB output descriptions to the encoder implementations in `dac.c`, `dfp.c`, and TV files. It also provides the flip event used by `crtc.c`.

## Risks

The backend explicitly disables atomic support, so callers must use legacy modeset paths. Creation must cleanly handle partial DCB failures and connector removal. Suspend/resume pinning assumes framebuffer and cursor BO lifetimes remain valid. State restoration order matters because encoders and CRTCs touch shared VGA/RAMDAC registers.

## Test/Build Signals

Build signals include successful linkage with all NV04 display object constructors. Runtime signals include correct connector/encoder enumeration from DCB, one- or two-head CRTC creation, flip event delivery, suspend/resume with restored modes and cursors, and clean unload with original display state restored.
