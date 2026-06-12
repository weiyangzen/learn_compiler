# Research: sources/linux/include/net/tc_act/tc_gact.h

## Purpose
Declares the generic TC action state and helper predicates for common action results such as OK, drop, trap, pipe, reclassify, continue, and goto chain.

## Important APIs/data structures
`struct tcf_gact` embeds `struct tc_action` and, under `CONFIG_GACT_PROB`, probabilistic action fields and packet counter. Helpers include `is_tcf_gact_ok()`, `is_tcf_gact_shot()`, `is_tcf_gact_trap()`, `is_tcf_gact_goto_chain()`, `tcf_gact_goto_chain_index()`, `is_tcf_gact_continue()`, `is_tcf_gact_reclassify()`, and `is_tcf_gact_pipe()`.

## Control flow
The generic predicate `__is_tcf_gact_act()` verifies the action type and compares `tcf_action`, using extended comparison for encoded actions such as goto-chain. Classifier/action code can query these helpers to identify simple actions without running them.

## Dependencies
Includes generic TC action APIs and UAPI gact definitions. Predicate bodies are active when `CONFIG_NET_CLS_ACT` is enabled.

## Integration points
Used by TC action execution, offload translation, classifier optimization, and code that needs to detect simple pass/drop/trap/goto behavior.

## Risks
Helpers depend on `a->ops->id` and encoded action values matching UAPI constants. Extended action masking must remain aligned with `TC_ACT_EXT_*` definitions or chain indexes can be misread.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_GACT`. Runtime signals include TC gact pass/drop/trap/goto behavior, probabilistic action tests, and hardware offload classification of simple actions.
