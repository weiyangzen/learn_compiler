# Research: sources/linux/drivers/gpu/drm/meson/meson_osd_afbcd.c

## Purpose

This file implements AFBC decoder operations for Meson OSD planes. It supports the older Amlogic AFBC decoder on GXM and the ARM Mali AFBC decoder on G12A, translating DRM AFBC modifiers and pixel formats into hardware register programming.

## Important APIs/Data Structures

- `meson_afbcd_gxm_ops` and `meson_afbcd_g12a_ops` are exported `struct meson_afbcd_ops` tables.
- GXM helpers validate RGB32 AFBC with mandatory YTR, no 32x8 blocks, and optional SPARSE/SPLIT modifiers.
- G12A helpers support RGB565, RGB888, XRGB/ARGB/XBGR/ABGR8888 with AFBC 1.2 features including SPLIT, TILED headers, and 32x8 superblocks.
- `meson_g12a_afbcd_bpp()` and `meson_g12a_afbcd_fmt_to_blk_mode()` provide stride and OSD block-mode translation for the primary plane.

## Control Flow

The primary plane detects AFBC buffers and stores modifier/format/size/address in `priv`. The AFBCD ops then initialize, reset, set up, enable, disable, or exit the decoder. GXM setup writes OSD1 AFBCD mode, size, header/body/chroma pointers, conversion buffer length, and pixel scopes directly. G12A initialization allocates/configures RDMA, holds the decoder in manual reset, then setup queues MAFBC surface 0 registers through `meson_rdma_writel_sync`: format, header address, dimensions, bounding box, internal output buffer address, and output stride. G12A enable masks relevant IRQs, enables surface 0, issues direct swap, and flushes RDMA so the register sequence is replayed on vsync.

## Dependencies

The file depends on DRM fourcc/modifier definitions, Linux bitfield helpers, Meson VIU state, Meson register definitions, and `meson_rdma` for synchronized G12A register updates.

## Integration Points

`meson_plane.c` calls these ops for primary OSD AFBC. G12A uses `MESON_G12A_AFBCD_OUT_ADDR` as an internal decoded-output address consumed by OSD1. Register definitions come from `meson_registers.h`; shared state lives in `priv->afbcd` and `priv->viu`.

## Risks

Several YUV and additional RGB formats are explicitly marked TOFIX. GXM size programming appears sensitive to width/height field ordering and undocumented chroma pointer bits. G12A uses a fixed internal output address, so hardware assumptions about private memory mapping must hold. RDMA buffering is limited to 4 KiB and overflow only warns once. Modifier validation rules differ sharply between GXM and G12A.

## Test/Build Signals

Build requires DRM fourcc AFBC modifier support and RDMA helpers. Runtime validation should include linear versus AFBC primary-plane updates, GXM YTR RGB AFBC, G12A 16x16 and 32x8 modifiers, split/tiled/sparse combinations, decoder disable/reset, and vsync-synchronized RDMA updates without decode or detiling IRQ errors.
