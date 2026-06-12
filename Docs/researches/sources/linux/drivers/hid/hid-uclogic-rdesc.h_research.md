# Research: sources/linux/drivers/hid/hid-uclogic-rdesc.h

## Purpose
Declares the fixed report descriptors, descriptor templates, placeholder protocol, report IDs, and UGEE probe data used by the UC-Logic HID driver.

## Important APIs/Data Structures
- Original descriptor size macros such as `UCLOGIC_RDESC_WPXXXXU_ORIG_SIZE`, `UCLOGIC_RDESC_TWHL850_ORIG*_SIZE`, and `UCLOGIC_RDESC_TWHA60_ORIG*_SIZE`.
- Placeholder heads `UCLOGIC_RDESC_PEN_PH_HEAD` and `UCLOGIC_RDESC_FRAME_PH_BTN_HEAD`.
- `enum uclogic_rdesc_ph_id`: indexes for X/Y logical/physical maxima, pressure maximum, and frame button maximum.
- Report ID macros for v1/v2 pen, frame buttons, touch, dial, battery, and Ugee G5 frame reports.
- Extern declarations for all descriptor arrays and `uclogic_rdesc_template_apply()`.

## Control Flow
This header contains no executable flow. It defines constants that guide descriptor selection, template substitution, and raw-event report routing in the C files.

## Dependencies
- Linux USB types for `__u8` and `size_t` usage through included headers.
- Implementations in `hid-uclogic-rdesc.c`.

## Integration Points
- Included by `hid-uclogic-params.c` to choose descriptors and generate parameterized templates.
- Included by rdesc KUnit tests to use placeholder macros and report IDs.
- Coordinates with `hid-uclogic-core.c` because report IDs declared here are used to classify raw pen/frame reports.

## Risks
- Typos in report ID or byte-offset macros propagate into descriptor generation and raw-event rewriting.
- Original-size macros are used as guards before replacing descriptors; inaccurate values can skip needed fixes or patch the wrong descriptor.
- Comments include model-specific meanings, so future descriptor additions should preserve naming consistency to avoid wrong table use.

## Test/Build Signals
- Header/implementation mismatches surface as compile or link errors.
- KUnit rdesc tests cover placeholder macro behavior through the exported template helper.
