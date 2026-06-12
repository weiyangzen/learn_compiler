# Research: sources/linux/sound/soc/amd/acp/acp-legacy-common.c

## Purpose
This file implements common legacy ACP hardware support shared by newer AMD ACP platform drivers. It provides resource descriptions, interrupt enable/disable helpers, PDM/I2S parameter restoration, power/reset/deinit helpers, machine selection, ACP configuration probing, and variant-specific hardware-ops initialization.

## Important APIs and Data Structures
- Exported resources `rn_rsrc`, `rmb_rsrc`, `acp63_rsrc`, and `acp70_rsrc` describe register offsets, IRQ masks, and PDM addresses for platform variants.
- Exported helpers include `acp_enable_interrupts()`, `acp_disable_interrupts()`, `restore_acp_pdm_params()`, `restore_acp_i2s_params()`, `acp_init()`, `acp_deinit()`, `acp_machine_select()`, `check_acp_config()`, and variant `*_hw_ops_init()` functions.
- `acp_common_hw_ops` supplies generic operations used to seed variant-specific `snd_acp_hw_ops` instances.
- Static helpers program PDM ring buffers/clocks, I2S DMA FIFO registers, ACP power, and reset sequencing.

## Control Flow
Platform drivers initialize an `acp_chip_info`, call a variant hardware-ops init function, then call `acp_init()` to power on and reset ACP. During resume or stream restoration, `restore_acp_pdm_params()` and `restore_acp_i2s_params()` replay stream settings into hardware registers. `check_acp_config()` reads PCI/ACPI/DMI state and sets capability flags for ACP3x, ACP6x, ACP63, or ACP70. `acp_machine_select()` chooses the machine-driver path based on the detected configuration.

## Dependencies
The file depends on common AMD ACP headers, PCI and ACPI APIs, the AMD machine config helper from `../mach-config.h`, register access helpers, and exported symbols consumed by platform-generation modules.

## Integration Points
It exports symbols in the `SND_SOC_ACP_COMMON` namespace for ACP PCI, platform-generation, I2S, PDM, and machine-selection code. Resource objects are consumed by Renoir, Rembrandt, ACP63, and ACP70 drivers to avoid duplicating offsets and IRQ definitions.

## Risks
Power/reset sequencing uses polling and hardware-specific masks; wrong timeouts or masks can leave ACP partially initialized. Configuration checks contain platform-specific branching, so new PCI revisions can be misclassified. Parameter restoration must match stream setup code exactly, or resume can produce silent streams or stale DMA/FIFO programming.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_ACP_LEGACY_COMMON`. Runtime signals include successful ACP init/deinit, enabled interrupts, correct machine selection logs or device creation, working PDM/I2S restore after suspend, and no namespace import warnings for consumers.
