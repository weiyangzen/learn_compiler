# Research: sources/linux/drivers/gpu/drm/i915/i915_ioctl.c

## Purpose
This file contains a small, isolated i915 ioctl implementation for reading a restricted set of MMIO registers from userspace.

## Important APIs and Data Structures
`struct reg_whitelist` describes an allowed register pair, graphics-version range, and access size. `reg_read_whitelist[]` currently allows render-ring timestamp reads for graphics versions 4 through 12. The exported handler is `i915_reg_read_ioctl()`.

## Control Flow
The ioctl scans the whitelist for an entry whose aligned offset matches `drm_i915_reg_read.offset` and whose graphics version range matches the device. It extracts low offset bits as flags. Under a runtime-PM wakeref, it reads the register using the size-specific uncore accessor. For 64-bit reads, it supports either a native 64-bit read or the `I915_REG_READ_8B_WA` two-32-bit workaround flag. Non-whitelisted or invalid flag/size combinations return `-EINVAL`.

## Dependencies
It depends on i915 device conversion, runtime PM, uncore MMIO accessors, render-ring timestamp register definitions, and the userspace DRM ioctl data structure.

## Integration Points
The handler is declared in `i915_ioctl.h` and is wired into the i915 ioctl table outside this file. It exposes a controlled diagnostic ABI without allowing arbitrary MMIO reads.

## Risks
The whitelist is the safety boundary. Adding registers with side effects or sensitive data would widen userspace access. Alignment and flag handling are strict; user-visible ABI compatibility depends on preserving existing timestamp behavior. Runtime PM must remain active across MMIO reads.

## Test/Build Signals
Build signals are type checking against DRM ioctl structures and register definitions. Runtime tests should cover valid timestamp reads, two-32-bit workaround reads, unsupported graphics versions, unaligned offsets, and invalid flags.
