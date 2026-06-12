# Research: sources/linux/include/net/tc_wrapper.h

## Purpose
Provides traffic-control indirect-call wrappers for action execution and classifier dispatch, mainly to reduce retpoline overhead when common built-in actions or classifiers are known.

## Important APIs/data structures
Key macros are `TC_INDIRECT_SCOPE`, `TC_INDIRECT_ACTION_DECLARE()`, and `TC_INDIRECT_FILTER_DECLARE()`. Important APIs are `tc_act()`, `tc_classify()`, and `tc_wrapper_init()`. Static keys `tc_skip_wrapper_act` and `tc_skip_wrapper_cls` control whether wrapper specialization is skipped.

## Control flow
With `CONFIG_MITIGATION_RETPOLINE`, `tc_act()` and `tc_classify()` compare the action or classifier function pointer against built-in known implementations and call them directly. If the skip static key is enabled or no match exists, they fall back to the indirect function pointer. `tc_wrapper_init()` enables skip keys on x86 without retpoline when multiple built-ins make the wrapper unnecessary. Without mitigation support, wrappers directly call the function pointers.

## Dependencies
Depends on `net/pkt_cls.h`, indirect call wrapper infrastructure, static keys, CPU feature checks, and many `CONFIG_NET_ACT_*` / `CONFIG_NET_CLS_*` build options.

## Integration points
Used by TC action execution and classifier evaluation paths. It bridges generic TC objects with concrete action/classifier implementations such as gact, mirred, pedit, skbedit, BPF, flower, u32, and others.

## Risks
The known-function list must stay synchronized with built-in action/classifier implementations. Incorrect static-key enablement can lose the intended performance benefit. Function signatures must remain exactly compatible with the indirect call declarations.

## Test/build signals
Build coverage requires combinations of retpoline mitigation, x86, TC actions, and classifiers. Runtime signals are unchanged packet classification/action behavior plus performance counters or ftrace showing direct calls when wrappers are active.
