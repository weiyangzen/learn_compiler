# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.c

## Purpose
Parses TC sample actions into mlx5e sample attributes for later psample offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_sample`. The parser fills `attr->sample_attr` with group, rate, and truncation data from `flow_action_entry`. The multi-table hook delegates to sample capability logic.

## Control Flow
Parsing validates sample parameters, records them in flow attributes, and marks the rule for sampling behavior. Multi-table classification determines whether a post-action table is needed for the non-sampled path.

## Dependencies
Includes `net/psample.h`, `act.h`, `en/tc_priv.h`, and `en/tc/act/sample.h`. Depends on psample action fields and mlx5e TC sample support.

## Integration Points
The action parser only records the sample request; `en/tc/sample.c` builds sampler objects, restore rules, and pre/post rules during offload.

## Risks
Sample rate or group misparsing affects user-visible psample output. Multi-table decisions must align with hardware register preservation and decap behavior.

## Test/Build Signals
Build requires psample definitions. Runtime signals include TC sample filters producing psample packets, correct truncation, and accepted/rejected multi-table combinations.
