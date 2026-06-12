# Research: sources/linux/sound/soc/amd/renoir/rn-pci-acp3x.c

## Purpose

`rn-pci-acp3x.c` is the Renoir ACP PCI parent driver for DMIC/PDM audio. It owns PCI enablement, ACP power/reset/clock setup, DMIC presence policy, child platform-device creation, MSI/shared IRQ selection, and PM lifecycle.

## Important APIs/Data Structures

- Module parameters `acp_power_gating` and `dmic_acpi_check` control power-off behavior and DMIC detection policy.
- `struct acp_dev_data` stores mapped ACP base, resources, and three child devices.
- `rn_acp_power_on()`, `rn_acp_power_off()`, `rn_acp_reset()`, `rn_acp_init()`, and `rn_acp_deinit()` implement ACP lifecycle.
- `rn_acp_quirk_table` blocks DMIC creation on listed Lenovo systems.
- `snd_rn_acp_probe()` creates `acp_rn_pdm_dma`, `dmic-codec`, and `acp_pdm_mach`.

## Control Flow

Probe first checks the global AMD ACP config policy, filters to PCI revision `0x01`, enables PCI regions, optionally enables MSI, maps ACP MMIO, and initializes hardware. DMIC creation is skipped if the module parameter disables it, if ACPI `_WOV` reports absent in auto mode, or if the DMI quirk table marks a known no-DMIC system. If DMIC is accepted, the driver allocates memory/IRQ resources, registers the PDM DMA, DMIC codec, and machine platform devices, and enables runtime PM. Remove unregisters children, deinitializes ACP, disables MSI, and releases PCI resources.

## Dependencies

The file depends on PCI, ACPI, DMI, platform-device, interrupt, delay, runtime PM APIs, `rn_acp3x.h`, and the external `snd_amd_acp_find_config()` declaration.

## Integration Points

It is the parent for `acp3x-pdm-dma.c` and `acp3x-rn.c`. It passes IRQ flags as platform data to the PDM DMA driver and creates the generic `dmic-codec` endpoint used by the machine driver.

## Risks

DMIC availability depends on firmware `_WOV`, the module parameter, and hard-coded DMI overrides; false negatives prevent the whole driver stack from appearing. The unregister-on-failure loop attempts all child indices, so partial registration requires platform unregister to tolerate unset entries. Optional power gating changes deinit behavior and can expose timing issues.

## Test/Build Signals

Build signals include PCI driver registration for AMD device `0x15e2` and Renoir revision filtering. Runtime signals include ACP power/reset success, optional MSI enablement, three child devices when DMIC is present, DMI override messages on listed systems, and clean suspend/resume through `rn_acp_init()`/`rn_acp_deinit()`.
