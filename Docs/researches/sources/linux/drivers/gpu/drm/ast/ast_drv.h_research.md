# Research: sources/linux/drivers/gpu/drm/ast/ast_drv.h

## Purpose
`ast_drv.h` is the central private header for the AST DRM driver, defining chip IDs, device state, planes, connector state, quirks, VBIOS mode data, DP constants, and cross-file prototypes.

## Important APIs/Data Structures
- `enum ast_chip`, `enum ast_tx_chip`, `enum ast_config_mode`, and `enum ast_dram_layout` model chip families, transmitter selection, configuration discovery, and DRAM layouts.
- `struct ast_device` embeds `struct drm_device`, MMIO mappings, VRAM, mode lock, transmitter-specific encoder/connector unions, firmware buffers, and capability flags.
- `struct ast_plane`, `struct ast_cursor_plane`, `struct ast_connector`, `struct ast_device_quirks`, and `struct ast_crtc_state` extend DRM objects.
- Prototypes cover generation device creation, POST helpers, memory init, mode config, cursor/DDC/output init, firmware backup, and DP launch.

## Control Flow
The header itself has no runtime flow, but it defines the object graph used from PCI probe through generation-specific setup and shared KMS operation.

## Dependencies
It depends on DRM CRTC/encoder/connector/framebuffer types, Linux IO/types, and AST register definitions from `ast_reg.h`.

## Integration Points
All listed AST implementation files include this header. It is the ABI between chip-specific creation files, the PCI driver, KMS mode code, DDC, cursor, DP501, and ASTDP output code.

## Risks
`struct ast_device` stores many cross-module fields, so changes have broad blast radius. Transmitter enum values must stay synchronized with detection and output initialization.

## Test/Build Signals
Full AST driver compile is the main build signal. Runtime signals include correct chip generation detection, output selection, mode configuration, cursor allocation, and DP/VGA connector initialization.
