# Research: sources/linux/drivers/hwtracing/Kconfig

## Purpose

This file defines the top-level "HW tracing support" menu and includes subordinate Kconfig files for hardware tracing subsystems.

## Important APIs/data structures

There are no C APIs or data structures. The important Kconfig operation is sourcing three subsystem files: `drivers/hwtracing/stm/Kconfig`, `drivers/hwtracing/intel_th/Kconfig`, and `drivers/hwtracing/ptt/Kconfig`.

## Control flow

When Kconfig parses this file, it opens a menu, loads the three subordinate Kconfig files in order, and then closes the menu. All options from those files appear under the common hardware tracing menu.

## Dependencies

Dependencies are delegated to the sourced subsystem Kconfig files. This top-level file only groups them.

## Integration points

The file integrates hardware tracing configuration into the wider kernel configuration hierarchy. It does not source CoreSight directly in this source snapshot; CoreSight configuration is represented separately by `drivers/hwtracing/coresight/Kconfig`.

## Risks

Forgetting to source a tracing subsystem here can hide its options from menuconfig. Conversely, sourcing a file whose path is absent breaks Kconfig parsing. Because this file is only a menu wrapper, dependency mistakes usually live in the included files rather than here.

## Test/build signals

Kconfig parsing should show a "HW tracing support" menu containing STM, Intel TH, and PTT entries. A basic validation is running configuration generation with this menu enabled and disabled to ensure all sourced paths resolve.
