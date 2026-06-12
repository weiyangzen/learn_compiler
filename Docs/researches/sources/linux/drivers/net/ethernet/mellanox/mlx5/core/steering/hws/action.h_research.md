# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.h

## Purpose
`action.h` defines the core Hardware Steering (HWS) action model shared by matchers, rules, action templates, action STE pools, and command programming. It gives the rest of the HWS steering code a compact representation of action STC slots, action WQE setters, default/shared STCs, and the `struct mlx5hws_action` union used for concrete action types.

## Important APIs and Data Structures
- `MLX5HWS_ACTION_MAX_STE`, STC index enums, and action data offsets define how many action STE stages a rule can use and where control, action data, and hit actions are placed in generated WQE data.
- `struct mlx5hws_action_default_stc` and `struct mlx5hws_action_shared_stc` hold reusable STC chunks with refcounts protected by the context control lock.
- `struct mlx5hws_actions_apply_data` packages queue, rule action array, WQE data/control pointers, common resources, table type, and dependency state for action application.
- `struct mlx5hws_actions_wqe_setter` is a dispatch table of setter callbacks for single, double, triple, hit, and control-counter action slots.
- `struct mlx5hws_action_template` stores processed setter stages and the user action type array for a matcher.
- `struct mlx5hws_action` is the central action object. Its union covers STC-backed modify-header, packet reformat, ASO, vport, destination object, destination array, flow sampler, header insert/remove, and range action data, plus non-STC objects such as flow actions, object IDs, and QPs.
- Public declarations include action type string conversion, default STC get/put, decap-L3 data preparation, template processing, action-combination validation, and single-STC allocation/free.

## Control Flow
The key inline path is `mlx5hws_action_apply_setter()`. It writes a control STC first, then either programs normal action slots or clears jumbo STE slots, calls the hit setter, and encodes the number of STC actions into the control STC index. Missing single/double/control setters are replaced with default NOP STCs from `common_res->default_stc`.

For non-jumbo rules, the function chooses between a triple-action combo and a single-plus-double combo. For jumbo rules, it zeros DW5-DW7 and their STC indexes, leaving only control and hit positions active.

## Dependencies
The header depends on HWS internal types from the surrounding subsystem: contexts, pools, send engines, WQE control segments, tables, rule actions, command forward tables, definers, and action type enums. It also relies on endian helpers such as `htonl()` and kernel-style fixed-width types.

## Integration Points
Action templates are consumed by matchers and BWC matchers when rules are inserted or updated. Action STE pool code uses `mlx5hws_action_alloc_single_stc()` and `mlx5hws_action_free_single_stc()` for jump-to-STE-table STCs. Debug dumping reads action templates and action type arrays. Range actions keep a definer and action STE table, tying this header to definer layout and action STE allocation.

## Risks
- The STC index and data offset constants are hardware-layout contracts; mistakes cause WQEs to program the wrong action slot.
- `mlx5hws_action_apply_setter()` assumes `setter->set_hit` is valid. Template processing must guarantee it.
- Default STC resources must be available before setters run; missing common resources would produce invalid STC indexes.
- The broad `struct mlx5hws_action` union makes lifetime and active-member discipline important, especially for objects that own firmware resources.

## Test/Build Signals
Build coverage should catch missing type declarations and enum drift across HWS headers. Runtime signals include successful rule insertion with NOP-filled action slots, jumbo and non-jumbo action templates, action update paths, and debug dumps showing expected action template types and STC indexes.
