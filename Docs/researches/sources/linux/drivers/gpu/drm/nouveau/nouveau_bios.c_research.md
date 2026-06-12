# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bios.c

## Purpose
This file implements Nouveau display BIOS parsing and legacy VBIOS script execution helpers used by the DRM display side. It parses BIT/BMP structures, DCB-related display data, LVDS/TMDS tables, flat-panel modes, init script pointers, and runs selected LVDS/TMDS/digital output scripts through the NVKM BIOS/init-script interfaces.

## Important APIs/Data Structures
- Data structures: `nvbios`, `drm_device`, `dcb_output`, `nouveau_drm`, `pci_dev`, `nvif_object`, `lvdstableheader`, `at`, `drm_display_mode`, `bit_entry`, `bit_table`, `dcb_table`, `nvkm_bios`.
- Enums: `LVDS_script`.
- Functions/prototypes: `nv_cksum`, `clkcmptable`, `run_digital_op_script`, `call_lvds_manufacturer_script`, `run_lvds_table`, `call_lvds_script`, `parse_lvds_manufacturer_table_header`, `get_fp_strap`, `parse_fp_mode_table`, `nouveau_bios_fp_mode`, `nouveau_bios_parse_lvds_table`, `run_tmds_table`, `parse_script_table_pointers`, `parse_bit_A_tbl_entry`, `parse_bit_display_tbl_entry`, `parse_bit_init_tbl_entry`, `parse_bit_i_tbl_entry`, `parse_bit_lvds_tbl_entry`, `parse_bit_M_tbl_entry`, `parse_bit_tmds_tbl_entry`, `bit_table`, `parse_bit_table`, `parse_bit_structure`, `parse_bmp_structure`.
- Macros/constants: `NV_CIO_CRE_44_HEADA`, `NV_CIO_CRE_44_HEADB`, `FEATURE_MOBILE`, `EDID1_LEN`, `BIOSLOG`, `LOG_OLD_VALUE`, `BIT_TABLE`.

## Control Flow
The parser first validates raw BIOS data with checksums and structure signatures, then decodes BIT or BMP table layouts into `nvbios` metadata and DCB table pointers. Display helpers derive flat-panel straps, parse FP mode tables into `drm_display_mode`, walk LVDS manufacturer tables, select scripts by enum/script indices, and call `nvbios_exec()` with a populated `nvbios_init` context. Initialization wires parsed BIOS state into the Nouveau DRM device; teardown releases allocated table data.

## Dependencies
- Includes: `"nouveau_drv.h"`, `"nouveau_bios.h"`, `"nouveau_reg.h"`, `"dispnv04/hw.h"`, `"nouveau_encoder.h"`, `<subdev/gsp.h>`, `<linux/io-mapping.h>`, `<linux/firmware.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts; Nouveau DRM client, connector, channel, and GEM state; Linux platform/PCI/ACPI device APIs.

## Integration Points
The implementation sits between legacy Nouveau DRM display code and NVKM BIOS helpers. It includes `nouveau_bios.h`, register definitions, NV04 display hardware helpers, encoder definitions, `subdev/gsp.h`, firmware loading, and io-mapping support. Its exported functions are consumed by display init, encoder setup, connector routing, and VBIOS init paths.

## Risks
VBIOS tables are versioned, vendor-specific, and often malformed. Risks include unchecked offsets into ROM images, incorrect BIT/BMP version handling, LVDS/TMDS script misselection, mode timing misparse, and running scripts with the wrong output/head context. Legacy macros such as `ROM16`/`ROM32` make bounds discipline especially important.

## Test/Build Signals
Build signals are compile coverage against many Nouveau display and NVKM BIOS headers. Runtime signals include BIOS parsing logs, valid DCB connector/output discovery, successful flat-panel mode extraction, and correct LVDS/TMDS script behavior during display bring-up; no standalone unit test is declared here.
