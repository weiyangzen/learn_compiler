# Research: sources/linux/drivers/media/pci/cx18/cx18-vbi.h

## Purpose
Declares cx18 VBI processing entry points for converting firmware VBI MDLs into raw or sliced VBI data.

## Important APIs/Data Structures
Declares `cx18_process_vbi_data(struct cx18 *cx, struct cx18_mdl *mdl, int streamtype)` and `cx18_used_line(struct cx18 *cx, int line, int field)`.

## Control Flow
The header contains no control flow. Its primary entry point is intended to be called only for VBI stream completions; the implementation returns immediately for non-VBI stream types.

## Dependencies
Depends on `struct cx18` and `struct cx18_mdl` declarations from the cx18 core headers.

## Integration Points
Included by VBI implementation and by capture paths that post-process completed VBI MDLs before userspace sees them.

## Risks
The declaration for `cx18_used_line` means callers may rely on a VBI line-selection helper defined elsewhere; mismatches between declaration and implementation would surface at link time.

## Test/Build Signals
Compile and link coverage verifies the exported VBI processing functions are available. Runtime validation is through successful raw/sliced VBI capture.
