# Research: sources/linux/drivers/fpga/of-fpga-region.c

## Purpose
This file provides Device Tree support for FPGA regions and overlay-driven FPGA programming. It registers platform regions for nodes compatible with `fpga-region`, parses overlay properties into `fpga_image_info`, obtains managers and bridges, and hooks OF overlay notifications.

## Important APIs/Data Structures
Key routines include `of_fpga_region_get_mgr()`, `of_fpga_region_get_bridges()`, `of_fpga_region_parse_ov()`, `of_fpga_region_notify_pre_apply()`, and `of_fpga_region_notify_post_remove()`. The notifier block `fpga_region_of_nb` receives overlay apply/remove events. The platform driver registers regions with `fpga_region_register()`.

## Control Flow
Probe finds an FPGA manager from the region node or ancestor region, registers a region with the OF bridge-get callback, populates child regions, and stores drvdata. On overlay pre-apply, the notifier finds the target region, rejects child regions with firmware names, parses firmware and flags, stores image info, and calls `fpga_region_program_fpga()`. On post-remove, it disables and releases bridges, frees image info, and clears the region pointer.

## Dependencies
The file depends on OF platform, OF overlay notifiers, FPGA manager/bridge/region frameworks, firmware-name overlay properties, and Device Tree bindings for `fpga-mgr`, `fpga-bridges`, and region timeout flags.

## Integration Points
It is the main glue between DT overlays and the generic FPGA region framework. It uses `of_fpga_mgr_get()` for manager lookup and `of_fpga_bridge_get_to_list()` for bridge acquisition. Low-level manager drivers receive image loads through `fpga_mgr_load()` after this overlay path prepares `fpga_image_info`.

## Risks
Overlay lifecycle is sensitive: a region may have only one active overlay image, and child regions cannot initiate programming before they exist in the live tree. Bridge references are held after successful programming until overlay removal. Combining `firmware-name` with `external-fpga-config` is rejected as ambiguous.

## Test/Build Signals
Build signals include OF overlay support and FPGA region/manager/bridge frameworks. Runtime signals include region probe logs, accepted overlays without firmware, rejected invalid overlays, firmware-triggered programming on pre-apply, and bridge/image cleanup on post-remove.
