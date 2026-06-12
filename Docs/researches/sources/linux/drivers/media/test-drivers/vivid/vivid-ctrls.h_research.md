# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-ctrls.h

## Purpose
`vivid-ctrls.h` exposes the vivid control setup/teardown API and the radio hardware seek mode enum used by radio receiver control logic.

## Important APIs/Data Structures
The header declares `enum vivid_hw_seek_modes` with bounded, wrap, and both seek behaviors. It exports `vivid_create_controls(struct vivid_dev *dev, bool show_ccs_cap, bool show_ccs_out, bool no_error_inj, bool has_sdtv, bool has_hdmi)` and `vivid_free_controls(struct vivid_dev *dev)`.

## Control Flow
Callers initialize a vivid instance, then call `vivid_create_controls()` after capability discovery so the implementation can conditionally create only supported controls. Teardown calls `vivid_free_controls()` to release all V4L2 handlers.

## Dependencies
The header relies on `struct vivid_dev` being visible to includers through surrounding vivid headers. It uses `bool`, so includers must already have standard kernel type definitions.

## Integration Points
Included by control users such as radio, SDR, video capture/output kthread files, and core vivid setup code. The seek enum is read by `vivid-radio-rx.c` and set by `vivid-ctrls.c`.

## Risks
The header has no local include for `struct vivid_dev` or `bool`; it assumes vivid include ordering. Any change to `vivid_create_controls()` parameters must be synchronized with the core setup path.

## Test/Build Signals
Build failures would appear as missing prototypes, enum values, or type visibility issues. Runtime validation is indirect through successful device registration and visible V4L2 controls.
