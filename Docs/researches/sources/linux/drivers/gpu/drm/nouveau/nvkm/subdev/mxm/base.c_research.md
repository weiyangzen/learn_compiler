# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/base.c

## Purpose
Constructs the MXM subdevice and locates a valid MXM System Information Structure through ROM, ACPI DSM, or ACPI WMI sources. It enables later DCB sanitization when configured.

## Important APIs/Data Structures
Exports `nvkm_mxm_new_`. Internal helpers include `mxm_shadow_rom_fetch`, `mxm_shadow_rom`, `mxm_shadow_dsm`, `wmi_wmmx_mxmi`, `mxm_shadow_wmi`, and `mxm_shadow`. `_mxm_shadow[]` is the source-probing table.

## Control Flow
Constructor allocates `struct nvkm_mxm`, reads the VBIOS MXM table/version, then tries each shadow source. Each candidate blob is validated by `mxms_valid`; invalid blobs are freed and the next source is tried. On success it logs MXMS version, optionally dumps structures, and sets `MXM_SANITISE_DCB` according to `NvMXMDCB`.

## Dependencies
Depends on BIOS MXM table helpers, I2C bus lookup/transfer, ACPI DSM, ACPI WMI, core option parsing, and MXMS validation helpers.

## Integration Points
Called by `nv50_mxm_new` before DCB sanitization. The resulting `mxm->mxms` buffer is parsed by `mxms.c` and edited/consulted by `nv50.c`.

## Risks
Firmware sources can return malformed or short buffers; validation is the main guard. ACPI/WMI paths are compile-time conditional. Failure to locate SIS is non-fatal, so downstream code must tolerate `mxm->mxms == NULL`.

## Test/Build Signals
Build varies with `CONFIG_ACPI` and `CONFIG_ACPI_WMI`. Runtime signals include debug logs for ROM/DSM/WMI probing, checksum validation, and optional DCB sanitization controlled by `NvMXMDCB`.
