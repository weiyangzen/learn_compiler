# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_cs.c

## Purpose

`evergreen_cs.c` validates and patches userspace command streams for Evergreen and Cayman Radeon GPUs. It covers graphics CP packet parsing, DMA command-stream parsing, and a stricter VM indirect-buffer parser. The file's central job is to reject unsafe register writes, bind command-stream addresses to validated relocation objects, derive tiling information from buffer metadata, and verify that render, depth, stencil, texture, streamout, DMA, and indirect draw accesses stay within their backing buffer objects.

## Important APIs/Data Structures

- `struct evergreen_cs_track` is the parser's mutable state tracker. It records color buffer state for up to twelve render targets, depth/stencil state, HTILE state, streamout buffers, indirect draw buffer size, tiling geometry, and the active register safety bitmap.
- `struct eg_surface` is a normalized surface geometry model. It holds command-stream values such as block dimensions, format, array mode, bank/tile parameters, and sample count, then receives computed bytes-per-element, layer size, pitch/height alignment, and base alignment.
- `evergreen_cs_parse()` is the KMS graphics command-stream entry point. It initializes `p->track`, selects Evergreen or Cayman register-safe bitmaps, decodes tile configuration, then dispatches type0/type2/type3 packets.
- `evergreen_dma_cs_parse()` is the DMA CS ioctl parser. It handles DMA packet layout, relocations, offset patching, bounds checks, and Cayman-only subcommands.
- `evergreen_ib_parse()` and `evergreen_dma_ib_parse()` validate VM IBs. VM graphics parsing rejects packet0 entirely and checks a narrower packet3/register policy; VM DMA parsing verifies packet shape without relocation patching.
- Validation helpers include `evergreen_surface_check*()`, `evergreen_surface_value_conv_check()`, `evergreen_cs_track_validate_cb()`, `evergreen_cs_track_validate_depth()`, `evergreen_cs_track_validate_stencil()`, `evergreen_cs_track_validate_texture()`, and `evergreen_cs_track_check()`.
- Register handling is concentrated in `evergreen_cs_handle_reg()`, while packet3 command handling is in `evergreen_packet3_check()`.

## Control Flow

The graphics parser starts in `evergreen_cs_parse()`. If no tracker exists, it allocates one, initializes default invalid/dirty state, reads the ASIC tile configuration, maps encoded pipe/bank/group/row fields into concrete values, and chooses either `evergreen_reg_safe_bm` or `cayman_reg_safe_bm`. It then repeatedly calls `radeon_cs_packet_parse()`, advances `p->idx`, and routes packet0 to `evergreen_cs_parse_packet0()`, packet2 to no-op handling, and packet3 to `evergreen_packet3_check()`. Any parse failure frees the tracker and returns an error.

Type0 packets are narrowly allowed: `evergreen_packet0_check()` permits only `EVERGREEN_VLINE_START_END`, delegated to `r600_cs_common_vline_parse()` with Evergreen CRTC register tables. Other type0 register writes are forbidden.

Packet3 parsing validates the opcode-specific count, obtains relocations where addresses are present, patches low/high address dwords in the IB, and enforces buffer bounds. Draw and dispatch packets call `evergreen_cs_track_check()` before execution-sensitive commands. State-setting packets check register ranges and call `evergreen_is_safe_reg()`; unsafe or specially handled registers flow into `evergreen_cs_handle_reg()`, where tracked state is updated and relocation-backed base registers are patched.

Surface validation converts GPU register encodings into real tiling geometry with `evergreen_surface_value_conv_check()`, then computes alignment and layer size through the mode-specific `evergreen_surface_check_*()` helpers. Color, depth, stencil, HTILE, texture, and mipmap paths then check format validity, base alignment, and final accessed size against `radeon_bo_size()`.

DMA CS parsing loops over DMA packet headers, decodes command, count, and subcommand, pulls source/destination relocations with `r600_dma_cs_next_reloc()`, patches offsets, and validates copied or written byte ranges. Supported commands are write, copy, constant fill, and NOP; many copy variants have distinct packet lengths and address layouts.

VM parsing separates graphics and DMA IBs. `evergreen_ib_parse()` rejects packet0, allows packet2, and sends packet3 to `evergreen_vm_packet3_check()`, which allows a known packet set and validates register operands with `evergreen_vm_reg_valid()`. `evergreen_dma_ib_parse()` only walks legal DMA packet shapes and subcommands.

## Dependencies

This file depends on Radeon core parser, buffer, ring, and relocation types from `radeon.h`, ASIC helpers from `radeon_asic.h`, common R600 helpers from `r600.h`, Evergreen/Cayman register definitions from `evergreend.h`, and register safety bitmaps from `evergreen_reg_safe.h` and `cayman_reg_safe.h`. It calls helpers such as `radeon_cs_packet_parse()`, `radeon_cs_packet_next_reloc()`, `radeon_get_ib_value()`, `radeon_bo_size()`, `r600_fmt_*()`, `r600_mip_minify()`, `evergreen_tiling_fields()`, and `r600_dma_cs_next_reloc()`.

## Integration Points

The file integrates with the DRM Radeon CS ioctl path through `struct radeon_cs_parser`, mutating `p->ib.ptr` so submitted command buffers contain GPU virtual/physical offsets derived from kernel-validated relocations. It integrates with memory management through `struct radeon_bo_list` and `radeon_bo_size()` bounds checks. It also integrates with hardware-family selection by applying Cayman-only packet/register rules and by selecting Cayman register-safe tables when `p->rdev->family >= CHIP_CAYMAN`.

## Risks

The file is a security boundary: missed relocations, incorrect size math, or an overly broad safe-register rule could allow userspace to make the GPU read/write outside approved buffer objects or program privileged state. Surface math is especially risk-prone because tile parameters, alignments, sample counts, mip levels, and legacy userspace workarounds interact. Several offsets are assembled from split low/high register fields, so masking and units must stay exact. Cayman/Evergreen family conditionals are another risk because accepting a packet on the wrong family may program undefined hardware behavior.

## Test/Build Signals

Useful build signals are successful compilation of the Radeon DRM driver with Evergreen and Cayman support and absence of missing register/macro definitions from `evergreend.h` and safe bitmap headers. Runtime signals include CS ioctl acceptance for valid Mesa/DDX command streams, rejection with `-EINVAL` and `dev_warn_once()` diagnostics for malformed packets, successful vline parsing, valid draw/dispatch execution after `evergreen_cs_track_check()`, and DMA buffer moves that complete without bounds warnings. VM tests should confirm packet0 rejection, packet3 policy enforcement, and legal DMA IB walking.
