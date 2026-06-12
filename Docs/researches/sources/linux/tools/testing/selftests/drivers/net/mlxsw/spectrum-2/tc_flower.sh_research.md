# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower.sh

## Purpose
This large Spectrum-2 test validates tc flower offload internals, especially mask handling, C-TCAM/A-TCAM interactions, delta rehashing, bloom filter behavior, ERP limits, group-size limits, and collision handling.

## Important APIs/Data Structures
`ALL_TESTS` enumerates mask, delta, bloom, ERP, group size, and collision tests. Helpers `tp_record`, `tp_record_all`, `__tp_hit_count`, `tp_check_hits`, and `tp_check_hits_any` inspect tracepoint or counter data. `TEST_RULE_BASE` anchors generated rule handles.

## Control Flow
Setup creates two simple hosts with clsact qdiscs. Individual tests add flower filters with specific masks and keys, send traffic where needed, and verify hit distribution or offload behavior. Delta and bloom tests create and remove batches of rules to force rehash or lookup-structure transitions.

## Dependencies
It sources forwarding `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`. Runtime dependencies include tc flower offload, mausezahn, jq, devlink, and Spectrum-2 mlxsw hardware features.

## Integration Points
The script directly exercises tc flower offload and driver internals observable through counters and tracepoints. It is not just a scale wrapper; it validates algorithmic behavior of the classifier implementation.

## Risks
These tests are sensitive to hardware generation, tracepoint availability, exact mask packing behavior, and timing of counter updates. They may need updates when mlxsw classifier internals change.

## Test/Build Signals
Signals include expected rule hits, successful or rejected rule insertion, correct behavior after rehash, maximum ERP/group-size handling, and collision test outcomes.
