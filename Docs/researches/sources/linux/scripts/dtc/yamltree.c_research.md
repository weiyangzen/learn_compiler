# Research: sources/linux/scripts/dtc/yamltree.c

## Purpose
`yamltree.c` emits a dtc in-memory device tree as YAML. It serializes properties, typed values, phandle markers, and child nodes through libyaml events, producing a document sequence containing the root mapping.

## Important APIs/data structures
- `dt_to_yaml(FILE *f, struct dt_info *dti)` is the exported entry point.
- `yaml_tree()` recursively emits `struct node` mappings.
- `yaml_propval()` emits a property name and value sequence or boolean `true` for empty properties.
- `yaml_propval_int()` and `yaml_propval_string()` handle typed scalar/sequence values.
- `yaml_error_name[]` maps libyaml error codes for fatal messages.

## Control flow
`dt_to_yaml()` initializes the emitter, emits stream/document/sequence events, emits the tree recursively, then closes the document and stream. Each non-deleted node becomes a YAML mapping. Each property becomes a key; zero-length values become `true`, while marked values become a flow sequence of typed strings or integer sequences.

## Dependencies
The file depends on libyaml, `dtc.h`, `srcpos.h`, marker traversal macros, dtb endian helpers, and the shared `die()` fatal path.

## Integration points
It is selected by dtc when YAML output is requested. It consumes the same `struct dt_info` and marker metadata as DTS output, but requires type markers to be present for non-empty properties.

## Risks
The code dies if a non-empty property has no markers, so upstream marker generation is mandatory. Strings are asserted to be NUL-terminated and 7-bit ASCII. Incorrect marker lengths can corrupt the value sequence or trigger assertions.

## Test/build signals
Builds must link libyaml successfully. Runtime signals include valid YAML output for typed cells, strings, phandle-marked cells tagged `!phandle`, deleted nodes being skipped, and fatal diagnostics that include libyaml error names.
