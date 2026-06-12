# Research: sources/linux/include/linux/context_tracking_state.h

## Purpose
Defines the per-CPU context-tracking state layout and inline readers used by RCU, idle, user, and guest context tracking.

## Important APIs/Data Structures
`enum ctx_state` names disabled, kernel, idle, user, guest, and max states. `struct context_tracking` conditionally contains user-tracking activity/recursion fields, an atomic packed state, and idle/NMI nesting counters. Bitfield macros define the packed atomic layout: `CT_STATE_MASK`, `CT_RCU_WATCHING_MASK`, `CT_RCU_WATCHING`, and related start/end/width constants. Inline helpers include `__ct_state()`, `ct_rcu_watching()`, CPU-specific RCU watching readers, nesting readers, `context_tracking_enabled()`, CPU-specific enabled checks, and `ct_state()`.

## Control Flow
Runtime users read per-CPU packed state atomically to determine current context and whether RCU is watching. User tracking uses a static key plus per-CPU active flag to avoid overhead when disabled. `ct_state()` disables preemption while reading this CPU's state.

## Dependencies
The header depends on percpu storage, static keys, context tracking IRQ declarations, atomics, bit operations, and config symbols for user, generic, and idle context tracking.

## Integration Points
This is the shared state contract for `context_tracking.h`, IRQ hooks, RCU dynticks, idle handling, and debugging helpers that inspect context state.

## Risks
The packed atomic bit layout must fit exactly, enforced by `static_assert()`. Changing `enum ctx_state` can require bit-width updates. RCU watching reads have ordering-sensitive variants; using the relaxed helper where acquire ordering is required can create subtle races.

## Test/Build Signals
Build all combinations of `CONFIG_CONTEXT_TRACKING`, `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_IDLE`, and RCU dynticks torture. Runtime signals include correct state reports, no static assertion failures, and stable RCU behavior during idle/user/guest transitions.
