# Research: sources/linux/drivers/gpu/drm/i915/gvt/reg.h

## Purpose
This header centralizes GVT-specific register offsets, bit definitions, and helper macros that are not directly provided by the shared i915 register headers or that need GVT-specific interpretation.

## Important APIs/Data Structures
- PCI constants cover class code, GMCH control, SWSCI, and OpRegion config offsets.
- OpRegion constants define CLID, SCIC, PARM, size, pages, VBT offset, and function/subfunction masks.
- Display helper macros map sprite stride, SKL flip events, and `REG_50080` pipe/plane registers.
- Mask helpers include `GFX_MODE_BIT_SET_IN_MASK()`, `IS_MASKED_BITS_ENABLED()`, and `IS_MASKED_BITS_DISABLED()`.
- Forcewake, ring-buffer, PCH GMBUS/GPIO, TRTT, ring exception/mode, VF guardband, BCS tile, and PCH panel-power registers are defined for GVT handlers.

## Control Flow
This file has no runtime control flow. Its macros are expanded by MMIO handlers, OpRegion emulation, display flip handling, ring handling, and platform setup code.

## Dependencies
The header assumes surrounding i915 definitions for `_MMIO`, `_PIPE`, pipe and plane enums, page size, register masks, and GTT page size. It is consumed by files in this source subset through GVT and i915 include chains.

## Integration Points
- `opregion.c` uses the OpRegion and SWSCI constants.
- `handlers.c` uses display, forcewake, ring, TRTT, and PCH register macros during MMIO handler registration and callbacks.
- `mmio_context.c` uses TRTT, ring, and VF guardband register definitions in engine context tables.
- `interrupt.c` and display handlers share flip event constants through the event enum.

## Risks
Several macros encode platform-specific register arithmetic; mistakes map guest writes to wrong virtual state or wrong events. OpRegion names include existing spelling quirks in macro identifiers, so cleanup can break callers if not coordinated. Macros with statement expressions rely on GNU C semantics used by the kernel.

## Test/Build Signals
Build coverage is the main signal: any missing i915 macro, enum, or invalid arithmetic usually fails compilation in the consuming files. Runtime validation is indirect through correct OpRegion handling, display flips, ring buffer emulation, and forcewake/MMIO behavior.
