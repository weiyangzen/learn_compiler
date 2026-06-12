# Research: sources/linux/include/linux/btf_ids.h

## Purpose
Defines data structures and macros for declaring BTF ID lists and sorted BTF ID sets that are emitted into the `.BTF_ids` section and resolved during linking.

## Important APIs/Data Structures
`struct btf_id_set` stores a count plus flexible array of IDs. `struct btf_id_set8` stores ID/flag pairs and set flags such as `BTF_SET8_KFUNCS`. Macros include `BTF_ID`, `BTF_ID_FLAGS`, `BTF_ID_LIST`, `BTF_SET_START/END`, `BTF_SET8_START/END`, and `BTF_KFUNCS_START/END`.

## Control Flow
Under `CONFIG_DEBUG_INFO_BTF`, macros emit assembler section records initialized to zero; `resolve_btfids` later fills them. Without BTF debug info, macros become inert static placeholders.

## Dependencies
Uses `linux/types.h`; the active path also needs compiler attributes and stringification helpers.

## Integration Points
Feeds BPF verifier tables, kfunc sets, tracing IDs, socket-type IDs, cgroup/map IDs, and other BTF-aware subsystems.

## Risks
The assembler layout is a contract with the external resolver; changing record order or sizes breaks ID resolution. Disabled configs produce empty sets that callers must tolerate.

## Test/Build Signals
Builds with `CONFIG_DEBUG_INFO_BTF` should produce `.BTF_ids` content and successful resolve steps. Non-BTF builds should compile with unused placeholder objects.
