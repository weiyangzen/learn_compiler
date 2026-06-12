# Research: sources/linux/net/sched/cls_matchall.c

## Purpose
`cls_matchall.c` implements the TC `"matchall"` classifier. It has a single filter that matches every packet unless software classification is skipped, then runs attached actions or returns a class result. It is useful for whole-device or whole-block action attachment and offload.

## Important APIs and Data Structures
- `cls_mall_ops` registers classifier kind `"matchall"`.
- `struct cls_mall_head` is the single filter instance. It stores TC extensions, class result, handle, flags, hardware count, per-CPU hit counters, deferred work, and a `deleting` marker.
- `mall_policy` accepts `TCA_MATCHALL_CLASSID` and `TCA_MATCHALL_FLAGS`.
- Offload is represented with `struct tc_cls_matchall_offload` and `TC_SETUP_CLSMATCHALL`.

## Control Flow
`mall_change()` rejects missing options and duplicate filters, parses user flags, allocates the single head, initializes extensions and per-CPU counters, validates actions, binds classid, and optionally sends a replace request to hardware. If hardware is not used, it marks the rule `NOT_IN_HW` and publishes it as `tp->root`.

`mall_classify()` loads the head under RCU, returns no match if absent or `skip_sw`, copies the result, increments the current CPU hit counter, and executes extensions. `mall_delete()` marks the filter as deleting and reports that it is the last filter. Walk skips absent or deleting filters. Destroy unbinds class state, destroys hardware state when applicable, and frees extension/per-CPU state immediately or through queued work depending on net reference lifetime.

Dump updates hardware stats when needed, exports classid, flags, aggregate per-CPU packet counter, extensions, and extension stats.

## Dependencies
This file depends on TC classifier infrastructure, `tcf_exts`, per-CPU allocation, class binding, TC flag helpers, and flow action offload helpers. It also uses RCU work for deferred destruction.

## Integration Points
User space configures it through `tc filter ... matchall`. Actions are attached through `TCA_MATCHALL_ACT`, classids through `TCA_MATCHALL_CLASSID`, and offload policy through TC flags. Drivers integrate via `TC_SETUP_CLSMATCHALL` for replace, destroy, stats, and reoffload callbacks.

## Risks
The classifier allows only one filter per proto, so repeated additions return `-EEXIST`. `skip_sw` requires a successful hardware installation; otherwise replacement fails. Per-CPU counters must be aggregated safely during dump. The `deleting` marker affects walk visibility before final destruction. Offload action setup and cleanup must be balanced on all error paths.

## Test/Build Signals
Build signal is module registration for alias `"matchall"`. Runtime tests should cover add, duplicate add failure, match-any action execution, classid binding, hit counter increments in `tc filter show`, `skip_sw` with and without hardware support, stats update, deletion, and reoffload callbacks.
