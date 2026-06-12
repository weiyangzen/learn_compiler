# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.c

## Purpose
`amdgpu_acp.c` implements AMD Audio Co-Processor IP block support for AMDGPU. It creates the CGS device, initializes ACP hardware, registers MFD child devices for DMA and DesignWare I2S endpoints, manages a generic PM domain, and provides IP block callbacks for suspend/resume and power gating.

## Important APIs/Data Structures
- The exported IP descriptor is `const struct amdgpu_ip_block_version acp_ip_block`.
- `acp_ip_funcs` implements `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, `suspend`, `resume`, `is_idle`, `set_clockgating_state`, and `set_powergating_state`.
- `struct acp_pm_domain` wraps `struct generic_pm_domain` with an AMDGPU device pointer.
- `adev->acp` stores parent device, CGS device, MFD cells, resources, private ACP data, and the PM domain.
- Register constants cover ACP control, status, soft reset, DMA/I2S/BT register ranges, and timeout limits.
- DMI quirk handling marks Jadeite-like systems for a reduced MFD layout.

## Control Flow
Software init sets `adev->acp.parent` and creates a CGS device. Hardware init calls `amd_acp_hw_init()` and treats `-ENODEV` as an AZ-audio board that should power-gate ACP and return success. Otherwise it validates MMIO size, creates a PM domain, selects a DMI-specific or default MFD layout, allocates resources and I2S platform data, registers MFD children, attaches them to the PM domain, asserts ACP soft reset, waits for reset-done, enables the clock, waits for status, and deasserts reset. Hardware fini reverses reset and clock state, removes children from the PM domain, removes MFD devices, and frees allocations.

## Dependencies
This file depends on Linux MFD, PM domain, platform device, ACPI/DMI, IRQ domain, PCI, DesignWare I2S, ALSA PCM definitions, AMDGPU CGS, `amdgpu_dpm_set_powergating_by_smu()`, `amdgpu_irq_create_mapping()`, and ACP firmware/interface functions from `acp_gfx_if.h`.

## Integration Points
The AMDGPU Makefile includes `amdgpu_acp.o` only under `CONFIG_DRM_AMD_ACP`. The ACP IP block plugs into the AMDGPU IP block lifecycle. It creates child devices named `acp_audio_dma` and `designware-i2s`, allowing the Linux audio stack to bind separate drivers. Power gating is delegated to SMU through the AMDGPU DPM layer.

## Risks
- Several allocations occur before MFD registration; failure paths must free all partial state and currently rely on common `failure` cleanup.
- `i2s_pdata` is passed as MFD platform data but only explicitly freed on failure; ownership/lifetime must match MFD expectations.
- Reset and clock wait loops use fixed timeout counts and `udelay(100)`, so slow hardware can fail init/fini.
- The `acp_hw_fini()` clock-disable wait checks for `val & 0x1`, which is notable because it waits for a set bit after clearing clock enable.
- DMI quirks materially change child device topology, so board identification errors affect audio device exposure.

## Test/Build Signals
Build requires `CONFIG_DRM_AMD_ACP` and ACP sub-Makefile objects. Runtime signals include successful `amd_acp_hw_init()`, creation of MFD child devices, I2S driver binding, working playback/capture endpoints, no timeout logs during reset/clock transitions, and correct power gating on suspend/resume.
