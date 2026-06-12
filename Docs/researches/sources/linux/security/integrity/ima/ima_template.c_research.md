# Research: sources/linux/security/integrity/ima/ima_template.c
## Purpose
This file manages IMA template descriptors, built-in/custom template selection, supported field lookup, template initialization, and restoration of serialized kexec measurement lists.

## Important APIs/Data Structures
- `builtin_templates[]` defines named formats such as `ima`, `ima-ng`, `ima-sig`, `ima-ngv2`, `ima-sigv2`, `ima-buf`, `ima-modsig`, and `evm-sig`.
- `supported_fields[]` maps field identifiers to initializer and show callbacks from `ima_template_lib.c`.
- `ima_template_desc_current()` returns the active template descriptor.
- `ima_template_desc_buf()` returns the `ima-buf` descriptor for buffer measurements.
- `template_desc_init_fields()` validates a format and optionally materializes its field pointer array.
- `ima_restore_measurement_list()` rehydrates binary runtime measurements after kexec.

## Control Flow
Boot parameters `ima_template=` and `ima_template_fmt=` select a named or custom format before setup is frozen. `ima_init_template()` initializes the current template and `ima-buf`. Lookup uses the RCU-protected `defined_templates` list. During kexec restore, the code validates the header, parses each entry header and template data, initializes unknown template formats on demand, reconstructs field data allocations, recalculates digest arrays when needed, and appends entries without extending PCRs.

## Dependencies
This code depends on IMA template structures from `ima.h`, field callbacks from `ima_template_lib.h`, RCU/spinlock list management, kexec header formats, TPM bank counts, canonical endian mode, and measurement queue restore APIs.

## Integration Points
Policy parsing can bind measurement rules to templates using `lookup_template_desc()` and `template_desc_init_fields()`. Measurement collection uses active descriptors to build template entries. Kexec resume uses `ima_restore_measurement_list()` to recover previous measurements into the runtime list.

## Risks
Custom format validation must reject empty, too-long, unknown, or excessive fields. Restored buffers are untrusted kernel inputs from a previous boot path; size, count, and end-of-buffer checks are critical. The legacy `ima` template is refused during restore. Template descriptor ownership is split between static built-ins and dynamically restored descriptors, so freeing fields incorrectly can corrupt shared descriptors.

## Test/Build Signals
Useful signals are booting with each built-in template, rejecting invalid `ima_template_fmt=`, policy rules using `template=`, kexec restore with canonical and native formats, and expected failure for incompatible header versions or oversized template names.
