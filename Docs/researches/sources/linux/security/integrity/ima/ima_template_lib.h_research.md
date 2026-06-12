# Research: sources/linux/security/integrity/ima/ima_template_lib.h
## Purpose
This header declares the template field show/init helpers and binary buffer parser used by IMA template descriptor code.

## Important APIs/Data Structures
- `ENFORCE_FIELDS` and `ENFORCE_BUFEND` are parse-time validation flags for `ima_parse_buf()`.
- The `ima_show_template_*()` declarations define the rendering contract for each supported field representation.
- The `ima_event*init()` declarations define the field-builder contract used by `supported_fields[]` in `ima_template.c`.

## Control Flow
There is no runtime control flow in the header. It provides prototypes so template descriptors can map field IDs to implementation functions and so restore code can parse serialized buffers with consistent enforcement flags.

## Dependencies
The header includes `seq_file` and `ima.h`, tying consumers to `enum ima_show_type`, `struct ima_field_data`, and `struct ima_event_data`.

## Integration Points
`ima_template.c` is the primary consumer, while `ima_template_lib.c` provides the definitions. Any new template field must add declarations here, an implementation in the library, and an entry in `supported_fields[]`.

## Risks
Prototype drift between this header and the field table can break template initialization at build time. Adding fields without updating all three locations leaves formats unparseable.

## Test/Build Signals
A successful build with all template fields enabled is the main signal. Runtime signals are successful initialization of built-in templates and successful kexec measurement restore using `ima_parse_buf()`.
