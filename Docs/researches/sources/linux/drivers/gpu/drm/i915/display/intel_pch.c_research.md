# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch.c

## Purpose
This file detects the platform controller hub type used for south display features and applies PCH-specific clock gating workarounds.

## Important APIs/Data Structures
Public APIs are `intel_pch_detect()` and `intel_pch_init_clock_gating()`. Internal helpers include `intel_pch_fake_for_south_display()`, `intel_pch_type()`, `intel_is_virt_pch()`, `intel_virt_detect_pch()`, and platform clock-gating functions for IBX, CPT, LPT, and CNP. The key data value is `display->pch_type`, using `enum intel_pch`.

## Control Flow
Detection first assigns fake PCH types for SoC/discrete platforms where south display is not behind a real PCH. Otherwise it scans Intel ISA bridge PCI devices, masks the device ID, maps it to a PCH type, and handles virtualized PCH IDs by inferring the likely PCH from platform flags. If display is disabled on a PCH platform, it uses `PCH_NOP`. Clock-gating init switches on the detected type and writes the relevant south display workaround registers.

## Dependencies
The file depends on PCI device enumeration, DRM logging, display platform flags/version macros, Intel display register access, and PCH register definitions from `intel_display_regs.h`.

## Integration Points
The detected PCH type gates many later display paths through `HAS_PCH_*()` macros. PCH display, refclk, FDI, LVDS, CRT, and clock gating logic depend on this classification.

## Risks
Misdetecting PCH compatibility selects wrong south-display sequences and register workarounds. Virtualized environments rely on heuristic platform-to-PCH mapping. The enum ordering matters because compatibility macros and comments assume sorted south display inheritance.

## Test/Build Signals
Runtime signals are "Found ... PCH", "Assuming PCH ID", fake-PCH, NOP-PCH, and "No PCH found" debug messages. Tests should include bare metal, no-display, guest/passthrough, and fake-PCH platforms.
