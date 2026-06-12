# Research: sources/linux/drivers/acpi/nvs.c

## Purpose
`nvs.c` tracks ACPI NVS memory regions and, when ACPI sleep support is enabled, provides the save/restore machinery that preserves those firmware-owned memory ranges across suspend and resume.

## Important APIs/Data Structures
The persistent registration list is `nvs_region_list`, which stores `struct nvs_region` entries added through `acpi_nvs_register()`.

Under `CONFIG_ACPI_SLEEP`, suspend/resume state is represented by `struct nvs_page` objects in `nvs_list`. Those objects record a chunk of physical NVS memory plus the kernel buffer used to save it.

Important entry points are:
- `acpi_nvs_register()`
- `acpi_nvs_for_each_region()`
- `suspend_nvs_alloc()`
- `suspend_nvs_save()`
- `suspend_nvs_restore()`
- `suspend_nvs_free()`

## Control Flow
`acpi_nvs_register()` records a physical NVS region in the generic list and, if sleep support exists, immediately expands it into per-page `nvs_page` descriptors via `suspend_nvs_register()`.

The suspend path is staged:
1. `suspend_nvs_alloc()` allocates one RAM page buffer per tracked NVS fragment.
2. `suspend_nvs_save()` maps or reuses access to each physical fragment and copies its contents into the allocated buffer.
3. `suspend_nvs_restore()` copies the saved bytes back into the original mapped address during resume, with interrupts disabled.
4. `suspend_nvs_free()` later frees buffers and unmaps mappings once restoration is no longer needed.

The generic iterator `acpi_nvs_for_each_region()` lets other code walk all registered NVS regions without knowing the list internals.

## Dependencies
The file depends on Linux list management, memory allocation, `acpi_os_get_iomem()` / `acpi_os_ioremap()` mapping helpers from the ACPI OSL, and conditional ACPI sleep support.

## Integration Points
This code sits between firmware-owned NVS declarations and the platform suspend path. ACPI sleep flows can call the suspend helpers to preserve state that firmware expects to survive across low-power transitions.

It also supports non-sleep consumers through `acpi_nvs_for_each_region()`, which can inspect registered NVS areas generically.

## Risks
The save/restore path mixes cached/reused ACPI mappings with temporary `ioremap` mappings and has to remember which unmap method to use later. Getting that wrong would leak or corrupt mappings.

The region registration logic splits arbitrary unaligned ranges into page fragments; incorrect fragment sizing would silently omit bytes from save/restore coverage.

Failure during save frees all tracking state buffers, so partial success does not survive an allocation or mapping failure.

## Test/Build Signals
The code is heavily gated by `CONFIG_ACPI_SLEEP`, so one build signal is whether the suspend helpers become real functions or stubs.

Runtime signals are the `Registering ACPI NVS region`, `Saving platform NVS memory`, and `Restoring platform NVS memory` logs, plus successful suspend/resume behavior on systems that require NVS preservation.
