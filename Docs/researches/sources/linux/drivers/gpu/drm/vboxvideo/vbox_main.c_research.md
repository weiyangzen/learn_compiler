# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_main.c

## Purpose
Initializes and tears down VirtualBox graphics hardware resources, guest HGSMI heap, VBVA acceleration buffers, host capability reporting, and basic support probing.

## Important APIs/Data Structures
- `vbox_report_caps()` sends VirtualBox capability flags to the host.
- `vbox_check_supported()` probes VBE DISPI interface ids through IO ports.
- `vbox_hw_init()` maps guest heap VRAM, creates a gen_pool, validates HGSMI, reads monitor count, allocates mode hints, and enables VBVA buffers.
- `vbox_hw_fini()` disables VBVA acceleration buffers.

## Control Flow
- Hardware init reads VRAM size, requests PCI BAR 0, maps the guest heap at the end of VRAM, creates a 16-byte-granularity pool, verifies config queries, clamps CRTC count, requires mode-hint support, and initializes per-screen VBVA.
- VBVA init reserves command buffers from available VRAM, maps them, sets per-screen context offsets, and asks the host to enable each buffer.

## Dependencies
- Depends on PCI BAR mapping, VBE IO ports, gen_pool, VirtualBox config queries, VBVA buffer helpers, and DRM logging.

## Integration Points
- Called by PCI probe before memory-management, mode, and IRQ setup; supplies `guest_pool`, VRAM sizing, and `num_crtcs` to the rest of the driver.

## Risks
- Available VRAM is reduced for guest heap and VBVA buffers; wrong accounting can overlap framebuffer and command memory.
- If host mode-hint/cursor reporting is absent the driver rejects initialization.

## Test/Build Signals
- Runtime signals include VRAM size logging, successful `hgsmi_test_query_conf()`, enabled VBVA buffers, and nonzero clamped CRTC count.
