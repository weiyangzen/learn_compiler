# Research: sources/linux/drivers/gpu/drm/gma500/intel_bios.h

## Purpose
This header defines the packed Intel VBT/BDB firmware structures, block IDs, device type/config constants, eDP link/power structures, scratch register bit definitions, and BIOS parser API used by GMA500.

## Important APIs/Data Structures
Important structures include `vbt_header`, `bdb_header`, `bdb_general_features`, `child_device_config`, `bdb_general_definitions`, `bdb_lvds_options`, `bdb_lvds_backlight`, `lvds_dvo_timing`, `bdb_lvds_lfp_data`, `bdb_sdvo_lvds_options`, `bdb_driver_features`, `edp_power_seq`, `edp_link_params`, and `bdb_edp`. It declares `psb_intel_init_bios` and `psb_intel_destroy_bios`. Constants define BDB section IDs, legacy and modern device types, GPIO/DDC pins, DVO ports, eDP bpp/rate/lane/pre-emphasis/voltage encodings, and GR18/SWF scratch bits.

## Control Flow
The header has no executable flow. `intel_bios.c` uses the block IDs and packed structures to walk firmware sections and populate private driver state. Connector code later consumes parsed child-device and panel fields.

## Dependencies
It forward-declares `struct drm_device` and relies on Linux integer typedefs and packing attributes from the kernel build environment.

## Integration Points
`intel_bios.c` is the main consumer. `cdv_intel_lvds.c` checks `child_device_config` device types and VBT LVDS state. `cdv_intel_dp.c` checks `DEVICE_TYPE_eDP` and DP port IDs. `cdv_device.c` and backlight paths include this header for BIOS-derived state and constants.

## Risks
The packed structures model firmware ABI, so field layout changes are high risk. Several constants support both pre-915 and newer device encodings, and connector detection must check the right combinations. The header is broad and exposes many scratch-bit definitions that can be misused without firmware context.

## Test/Build Signals
Build success confirms structure definitions compile under kernel packing rules. Runtime signals include correct parsing of VBT blocks, eDP/LVDS child devices matching hardware, and stable panel timing/backlight/eDP link behavior derived from these structures.
