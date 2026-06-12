# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msvld/mcp89.c

## Purpose
Defines the MCP89 MSVLD variant using G98-style Falcon initialization and the integrated GT21A class id.

## Important APIs/Data Structures
`mcp89_msvld` is a `struct nvkm_falcon_func` using `g98_msvld_init` and exposing `IGT21A_MSVLD`. `mcp89_msvld_new()` constructs it.

## Control Flow
Construction calls `nvkm_msvld_new_()`. Runtime init reuses `g98_msvld_init()`.

## Dependencies
Includes `priv.h` and `<nvif/class.h>`.

## Integration Points
Adds integrated MCP89/GT21A video decode support to the MSVLD base path.

## Risks
Class id and init callback must match integrated hardware behavior. Incorrect class exposure would affect userspace object creation.

## Test/Build Signals
Runtime signal is successful `IGT21A_MSVLD` class creation and Falcon init.
