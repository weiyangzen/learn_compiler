# Research: sources/linux/drivers/usb/dwc3/io.h

## Purpose
This header provides the canonical DWC3 register accessors used by the core, gadget, host-adjacent, and PHY support code. The accessors compensate for the driver's MMIO mapping starting at the DWC3 global register area while DWC3 register offsets are expressed from the xHCI address space, and they emit tracepoints for each register read/write.

## Important APIs/Data Structures
- `dwc3_readl(struct dwc3 *dwc, u32 offset)` reads a 32-bit register from `dwc->regs + offset - DWC3_GLOBALS_REGS_START`.
- `dwc3_writel(struct dwc3 *dwc, u32 offset, u32 value)` writes a 32-bit register with the same offset translation.
- Both helpers call `trace_dwc3_readl()` or `trace_dwc3_writel()` with the documentation-style base and offset.

## Control Flow
Callers pass DWC3 register offsets. The helper translates the offset to the actual mapped base, performs the raw `readl()` or `writel()`, then records a trace event using the original hardware-documentation address model. There is no locking; callers must use their own synchronization.

## Dependencies
The header depends on Linux I/O accessors, DWC3 tracepoints, debug helpers, and core register constants. It assumes `struct dwc3` has a valid `regs` mapping and xHCI resource base for trace metadata.

## Integration Points
- Used broadly by DWC3 files to keep register offset translation consistent.
- Integrates with `trace.h` so low-level register traffic can be captured through Linux ftrace.
- Its offset convention is tied to how core probe maps the global register resource.

## Risks
- Passing an offset outside the expected DWC3/xHCI register model can read or write the wrong MMIO address because the accessor always subtracts `DWC3_GLOBALS_REGS_START`.
- The helpers do not impose barriers beyond normal MMIO accessor semantics; command/TRB ordering must be handled by callers.
- Tracepoint arguments depend on a valid `dwc->xhci_resources[0].start`; early or partially initialized state can make traces less useful.

## Test/Build Signals
- Compile coverage comes from any DWC3 source including this header.
- Runtime validation is indirect: correct DWC3 probe, mode initialization, register tracing, and absence of bad MMIO access during gadget/host operation.
