# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_acpi.c

## Purpose
This file implements Nouveau ACPI integration for Optimus/v1 DSM detection, VGA switcheroo registration, discrete-GPU power/mux DSM calls, ACPI EDID retrieval for internal panels, and ACPI video backlight registration wrappers.

## Important APIs/Data Structures
- Data structures: `nouveau_dsm_priv`, `pci_dev`, `vga_switcheroo_handler`, `acpi_buffer`, `drm_device`, `drm_connector`, `acpi_device`.
- Enums: `vga_switcheroo_state`, `vga_switcheroo_client_id`.
- Functions/prototypes: `nouveau_is_optimus`, `nouveau_is_v1_dsm`, `nouveau_optimus_dsm`, `nouveau_dsm_get_optimus_functions`, `nouveau_dsm`, `nouveau_dsm_switch_mux`, `nouveau_dsm_set_discrete_state`, `nouveau_dsm_switchto`, `nouveau_dsm_power_state`, `nouveau_dsm_get_client_id`, `nouveau_dsm_pci_probe`, `nouveau_dsm_detect`, `nouveau_register_dsm_handler`, `nouveau_switcheroo_optimus_dsm`, `nouveau_unregister_dsm_handler`, `nouveau_acpi_edid`, `nouveau_acpi_video_backlight_use_native`, `nouveau_acpi_video_register_backlight`.
- Macros/constants: `NOUVEAU_DSM_LED`, `NOUVEAU_DSM_LED_STATE`, `NOUVEAU_DSM_LED_OFF`, `NOUVEAU_DSM_LED_STAMINA`, `NOUVEAU_DSM_LED_SPEED`, `NOUVEAU_DSM_POWER`, `NOUVEAU_DSM_POWER_STATE`, `NOUVEAU_DSM_POWER_SPEED`, `NOUVEAU_DSM_POWER_STAMINA`, `NOUVEAU_DSM_OPTIMUS_CAPS`, `NOUVEAU_DSM_OPTIMUS_FLAGS`, `NOUVEAU_DSM_OPTIMUS_POWERDOWN_PS3`, `NOUVEAU_DSM_OPTIMUS_NO_POWERDOWN_PS3`, `NOUVEAU_DSM_OPTIMUS_FLAGS_CHANGED`, `NOUVEAU_DSM_OPTIMUS_SET_POWERDOWN`, `OPTIMUS_ENABLED`, `OPTIMUS_STATUS_MASK`, `OPTIMUS_STATUS_OFF`.

## Control Flow
Under `CONFIG_VGA_SWITCHEROO`, detection walks display-class PCI devices, filters NVIDIA devices, checks bridge D3/PR3 support, probes `_DSM` GUID support, records Optimus or legacy mux capabilities in `nouveau_dsm_priv`, and registers a `vga_switcheroo_handler`. Switch requests route through DSM LED/power functions, while Optimus powerdown calls optional flags then caps DSM methods unless PR3 means DSM should be skipped. Outside switcheroo builds, the registration and Optimus hooks compile to stubs. EDID flow maps LVDS/eDP connectors to ACPI video display types and calls `acpi_video_get_edid()`.

## Dependencies
- Includes: `<linux/pci.h>`, `<linux/acpi.h>`, `<linux/slab.h>`, `<linux/mxm-wmi.h>`, `<linux/vga_switcheroo.h>`, `<drm/drm_edid.h>`, `<acpi/video.h>`, `"nouveau_drv.h"`, `"nouveau_acpi.h"`.
- Type dependencies: Nouveau DRM client, connector, channel, and GEM state; Linux platform/PCI/ACPI device APIs.

## Integration Points
The file is used by Nouveau probe/remove and display code through `nouveau_acpi.h`. It depends on Linux ACPI, PCI, MXM WMI, VGA switcheroo, DRM connector/EDID helpers, and ACPI video backlight APIs. `nouveau_backlight.c` uses the native-backlight and ACPI-backlight wrapper functions.

## Risks
ACPI firmware behavior varies widely, so `_DSM` argument formatting, GUID support checks, PR3 handling, and mux/power sequencing are fragile. Global `nouveau_dsm_priv` state assumes one detected switching handle. Incorrect detection can cause broken power management, missing switcheroo registration, or duplicate/conflicting backlight interfaces.

## Test/Build Signals
Compile-time coverage is split by `CONFIG_VGA_SWITCHEROO`. Runtime signals include kernel log messages for MXM GUID, Optimus DSM, PR support, and switcheroo registration, plus successful EDID retrieval and ACPI/native backlight selection on LVDS/eDP systems.
