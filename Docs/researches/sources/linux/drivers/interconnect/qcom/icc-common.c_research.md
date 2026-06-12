# Research: sources/linux/drivers/interconnect/qcom/icc-common.c

## Purpose
`icc-common.c` provides a Qualcomm-specific extended OF translation helper that supports optional path tags in interconnect specifiers.

## Important APIs/Data Structures
The exported API is `qcom_icc_xlate_extended(const struct of_phandle_args *spec, void *data)`. It returns `struct icc_node_data`, filling `node` and optionally `tag` when the specifier has two arguments.

## Control Flow
The function first calls generic `of_icc_xlate_onecell()` to resolve the node. It allocates `icc_node_data`, stores the node, copies `spec->args[1]` as the tag when present, and warns if more than two arguments are supplied.

## Dependencies
The file depends on OF phandle args, allocation helpers, interconnect provider structures, and the generic onecell translator from `core.c`.

## Integration Points
Qualcomm providers, especially RPM/SMD providers in this subset, set `provider->xlate_extended = qcom_icc_xlate_extended` so consumers can tag votes for active/sleep buckets or other provider-specific aggregation behavior.

## Risks
The helper only warns for extra arguments and silently ignores them, so malformed device tree data may partially work with wrong semantics. Allocation failures propagate to consumer path acquisition.

## Test/Build Signals
The object is built into `interconnect_qcom.o` when `CONFIG_INTERCONNECT_QCOM` is enabled. Runtime signal is successful parsing of two-cell Qualcomm interconnect specifiers with tags reaching provider aggregation.
