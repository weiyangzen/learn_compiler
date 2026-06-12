# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_acpi.c

## Purpose
`amdgpu_acpi.c` implements AMDGPU ACPI integration. It discovers and verifies ATIF and ATCS firmware interfaces, handles ACPI video and AC power notifications, exposes PCIe performance, SmartShift, UMA, backlight, reset-policy, S3/S0ix, and XCC NUMA/TMR metadata helpers.

## Important APIs/Data Structures
- ATIF state is represented by `struct amdgpu_atif`, with notification flags, function flags, notification command config, backlight device, and backlight capabilities.
- ATCS state is represented by `struct amdgpu_atcs`, with function flags for external state, PCIe performance, device-ready, bus width, UMA size, power shift, and UMA allocation.
- XCC enumeration uses `struct amdgpu_acpi_dev_info`, `struct amdgpu_acpi_xcc_info`, global `amdgpu_acpi_dev_list`, and `numa_info_xa`.
- Public APIs include `amdgpu_acpi_detect()`, `amdgpu_acpi_release()`, `amdgpu_acpi_init()`, `amdgpu_acpi_fini()`, PCIe request helpers, SmartShift update, UMA allocation, TMR/memory info queries, backlight caps, reset-policy helpers, and S3/S0ix checks.

## Control Flow
Detection scans display-class PCI devices for ACPI `ATIF` and `ATCS` handles, verifies interfaces, reads notification parameters, queries backlight transfer characteristics, and enumerates XCC ACPI devices. Runtime init selects a backlight device when brightness notifications are supported and registers an ACPI notifier. The notifier forwards AC power events to PM handling and ATIF video notifications to the SBIOS request handler. ATCS helper calls build ACPI buffers, invoke firmware methods, parse returned buffers, and return feature-specific results.

## Dependencies
The file depends on Linux PCI, ACPI, backlight, xarray, power supply, runtime PM, suspend state, ACPI video/table headers, AMD ACPI method structures from `amd_acpi.h`, AMDGPU PM/display helpers, AtomBIOS display structures, DRM helper HPD events, and optional `CONFIG_ACPI_NUMA`, `CONFIG_SUSPEND`, `CONFIG_AMD_PMC`, and `CONFIG_DRM_AMD_ISP`.

## Integration Points
`amdgpu.h` declares the public APIs. Driver load calls ACPI detect/release globally and per-device init/fini for notifier registration. Power management uses SmartShift, S0ix/S3, PCIe performance request, and reset-policy helpers. Display code consumes backlight caps and HPD events. XCP/GPU partition code can query XCC memory and TMR information through the ACPI device list.

## Risks
- ACPI buffer parsing trusts firmware-provided size fields after minimum checks; malformed firmware can disable features or cause incorrect capability data.
- Global `amdgpu_acpi_priv` means ATIF/ATCS state is shared, so multi-GPU systems depend on detection order and handle selection.
- `amdgpu_acpi_pcie_performance_request()` returns success after retries even if final state remains in progress.
- XCC enumeration assumes sequential HID discovery and stops at the first missing HID.
- S0ix support is gated by firmware FADT, APU generation, GFXOFF, and `CONFIG_AMD_PMC`; incorrect platform firmware causes fallback behavior.

## Test/Build Signals
Build with `CONFIG_ACPI`, `CONFIG_SUSPEND`, `CONFIG_ACPI_NUMA`, and optional ISP coverage validates compile paths. Runtime signals include ATIF/ATCS debug discovery logs, backlight notification handling, AC/DC PM notifications, successful PCIe performance requests, SmartShift PSC calls, valid XCC TMR/NUMA queries, and expected S3/S0ix policy decisions.
