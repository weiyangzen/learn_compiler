# Research: sources/linux/drivers/hid/hid-uclogic-rdesc.c

## Purpose
Provides fixed HID report descriptors, descriptor templates, UGEE probe bytes, and the template-application helper used by the UC-Logic tablet driver.

## Important APIs/Data Structures
- Exported `uclogic_rdesc_*_arr` and `uclogic_rdesc_*_size` pairs: fixed descriptors for legacy tablets and templates for v1/v2/UGEE/XP-PEN pen and frame reports.
- `uclogic_ugee_v2_probe_arr`, `uclogic_ugee_v2_probe_size`, and `uclogic_ugee_v2_probe_endpoint`: magic initialization payload for UGEE v2 devices.
- `UCLOGIC_RDESC_FRAME_BUTTONS_BYTES`: helper macro for frame button descriptor snippets.
- `uclogic_rdesc_template_apply()`: kmemdup-based template copier that replaces pen and frame placeholders with little-endian parameter values.

## Control Flow
Most of the file is static data exported as const arrays. `uclogic_rdesc_template_apply()` copies the input template, scans forward for pen placeholder heads (`0xFE, 0xED, 0x1D`) or frame button heads (`0xFE, 0xED`), checks the following placeholder ID is in range, and writes either a 32-bit parameter value or a `Usage Maximum` item plus 16-bit value. Unknown or incomplete placeholder sequences are left untouched.

## Dependencies
- `hid-uclogic-rdesc.h` for macros, placeholder IDs, and declarations.
- Kernel allocation, unaligned stores, and endian conversion helpers.
- KUnit export macro for the template helper.

## Integration Points
- `hid-uclogic-params.c` uses the arrays and templates to build replacement descriptors after probing tablet parameters.
- `hid-uclogic-core.c` serves concatenated descriptors to HID core through report fixup.
- `hid-uclogic-rdesc-test.c` directly tests `uclogic_rdesc_template_apply()`.

## Risks
- Descriptor arrays are opaque bytecode; small byte mistakes can break HID parsing or user-space interpretation.
- Template placeholder IDs must stay synchronized with `enum uclogic_rdesc_ph_id` and params parsing.
- The helper performs same-size in-place substitution; it cannot support placeholders that need descriptor length changes.
- Fixed descriptor selection elsewhere often depends on original descriptor sizes, so array sizes are part of the driver ABI.

## Test/Build Signals
- KUnit tests cover template substitution behavior.
- Build validates exported symbol declarations against the header.
- Runtime HID parse success is the main validation for each descriptor array.
