# Research: sources/linux/drivers/gpu/drm/amd/acp/acp_hw.c

## Purpose

`acp_hw.c` contains the AMD ACP hardware initialization check used by AMDGPU integration. It verifies whether the ACP block is configured for the supported I2S mode and rejects unsupported Azalia mode for the handled hardware version.

## Important APIs/Data Structures

The exported-in-header function is `amd_acp_hw_init(struct cgs_device *cgs_device, unsigned acp_version_major, unsigned acp_version_minor)`. It uses `struct cgs_device` and `cgs_read_register()` from the CGS interface, plus local constants `ACP_MODE_I2S`, `ACP_MODE_AZ`, and register offset `mmACP_AZALIA_I2S_SELECT`.

## Control Flow

The function defaults `acp_mode` to I2S. For ACP version 2.2, it reads `mmACP_AZALIA_I2S_SELECT` from the CGS device to determine the actual mode. If the resulting mode is not I2S, it returns `-ENODEV`; otherwise it returns success.

## Dependencies

The file includes memory/slab/device/delay/errno headers and `acp_gfx_if.h`. Functionally, it depends on the CGS register access API supplied through `cgs_common.h`.

## Integration Points

AMDGPU ACP setup calls `amd_acp_hw_init()` through the declaration in `acp_gfx_if.h`. The function acts as a hardware-mode gate before ACP I2S audio support proceeds.

## Risks

Only ACP version 2.2 reads the mode register; other versions assume I2S. If future versions need explicit mode checks, this function may accept unsupported configurations. A CGS register read returning unexpected values causes `-ENODEV`, preventing ACP initialization.

## Test/Build Signals

Build signals include `acp_hw.o` compiling into AMDGPU when ACP support is enabled. Runtime signals are success for I2S mode and `-ENODEV` for non-I2S mode on version 2.2 hardware.
