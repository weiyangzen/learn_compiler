# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.c

## Purpose
This file hooks NVKM devices into Linux ACPI notifications so Nouveau can react to AC adapter power-source changes.

## Important APIs/Data Structures
- `nvkm_acpi_ntfy()` is an ACPI notifier callback compiled only under `CONFIG_ACPI`.
- `nvkm_acpi_init()` installs the notifier into `device->acpi.nb`.
- `nvkm_acpi_fini()` unregisters the notifier.

## Control Flow
On init, the device stores `nvkm_acpi_ntfy` in its notifier block and registers with ACPI. When ACPI emits an event whose device class is `"ac_adapter"`, the callback invokes `nvkm_clk_pwrsrc(device)` to refresh clock power-source policy. Fini unregisters the notifier.

## Dependencies
The file depends on `acpi.h`, `<core/device.h>`, and `<subdev/clk.h>`. ACPI-specific code is compiled behind `CONFIG_ACPI`.

## Integration Points
`device/base.c` calls `nvkm_acpi_init()` after device/subdev init and `nvkm_acpi_fini()` during device fini. The clock subdev consumes the notification by updating power-source state.

## Risks
The callback assumes ACPI event payloads are `struct acpi_bus_event`. If notifications arrive after teardown or without a clock subdev, behavior depends on the clock helper. Under non-ACPI builds these functions become no-op wrappers, so power-source updates rely on other paths.

## Test/Build Signals
Build should succeed with and without `CONFIG_ACPI`. Runtime validation includes AC adapter plug/unplug events causing `nvkm_clk_pwrsrc()` activity and clean unregister during suspend or driver unload.
