# Research: sources/linux/drivers/pinctrl/devicetree.c

## Purpose

This file converts device-tree pinctrl properties into pinctrl mapping entries and provides helper APIs for pin controller bindings that encode indexed argument lists. It is the bridge between `pinctrl-N` properties and the generic mapping/state machinery in `core.c`.

## Important APIs/Data Structures

`struct pinctrl_dt_map` records a DT-generated map chunk, the controller that allocated it, and its entry count. Public APIs are `pinctrl_dt_to_map()`, `pinctrl_dt_free_maps()`, `of_pinctrl_get()`, `pinctrl_count_index_with_args()`, and `pinctrl_parse_index_with_args()`.

Key helpers are `dt_to_map_one_config()`, `dt_remember_or_free_map()`, `dt_remember_dummy_state()`, `pinctrl_find_cells_size()`, `pinctrl_get_list_and_count()`, and `pinctrl_copy_args()`.

## Control Flow

`pinctrl_dt_to_map()` walks `pinctrl-0`, `pinctrl-1`, and following properties on the consumer node. It names states from `pinctrl-names` when present or the numeric suffix otherwise. For each phandle, `dt_to_map_one_config()` climbs parent nodes until it finds a registered pin controller, calls that controller's `dt_node_to_map()` op, then registers and remembers the generated maps. Empty states create a dummy-state map. On error, all remembered DT maps are freed and unregistered.

The indexed-argument helpers locate `#pinctrl-cells` on the parent or grandparent, calculate entry counts, and copy one selected entry into `of_phandle_args`.

## Dependencies

This file depends on OF APIs, pinctrl controller ops, `core.h` map registration, dynamic allocation, and controller-provided `dt_node_to_map()` / `dt_free_map()` callbacks.

## Integration Points

Consumer device nodes integrate through `pinctrl-N` and `pinctrl-names`. Pin controller drivers integrate by implementing DT map parsing callbacks. `of_pinctrl_get()` lets other code find a registered controller from a device node.

## Risks

Controller lookup can defer probe when modules are enabled and no `pinctrl-use-default` fallback is present. Missing or malformed phandles abort state creation. `dt_free_map()` frees duplicated `dev_name` fields and then delegates map-specific cleanup; drivers must release any per-map allocations they create. Dummy states have no controller and follow a separate free path.

## Test/Build Signals

Build signals require `CONFIG_OF` and pinctrl core. Runtime signals include correct parsing of named and unnamed states, valid behavior for empty pinctrl states, probe deferral when controllers are absent, and correct cleanup on failed DT parsing or device unbind.
