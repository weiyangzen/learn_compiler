# Research: sources/linux/drivers/gpu/drm/xe/xe_pci_rebar.h

## Purpose
`xe_pci_rebar.h` exposes the Xe helper that resizes the VRAM/local-memory BAR during PCI probe.

## Important APIs/Data Structures
- `xe_pci_rebar_resize(struct xe_device *xe)` performs the resize attempt.
- `struct xe_device` is forward-declared.

## Control Flow
No control flow is implemented here. The header defines a single probe-time call point.

## Dependencies
The header has no includes and relies on a forward declaration to keep dependencies small.

## Integration Points
- Included by `xe_pci.c`, which invokes the helper before full device probe.
- Implemented by `xe_pci_rebar.c`.

## Risks
- Callers must only use it after PCI resources and `xe->drm.dev` are valid.
- The API has no return value, so failures are intentionally diagnostic-only and must not be treated as fatal by callers.

## Test/Build Signals
- Compile/link coverage validates the declaration against the implementation.
- Probe logs from the `.c` file are the practical signal.
