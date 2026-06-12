# Research: sources/linux/include/linux/jump_label_ratelimit.h

## Purpose
`jump_label_ratelimit.h` adds deferred decrement support for static keys so branch disabling can be rate-limited. This protects systems from excessive runtime code patching when branch state is exposed to high-frequency events.

## Important APIs and Data Structures
With `CONFIG_JUMP_LABEL`, it defines `struct static_key_deferred`, `struct static_key_true_deferred`, and `struct static_key_false_deferred`, each carrying a key, timeout, and delayed work. APIs/macros include `static_key_slow_dec_deferred()`, `static_branch_slow_dec_deferred()`, `static_key_deferred_flush()`, `jump_label_rate_limit()`, and deferred static-key definition macros.

## Control Flow
Increment paths still use normal static-branch increments. Decrement paths can schedule delayed work via `__static_key_slow_dec_deferred()`; flushing forces pending delayed state to complete. Without jump labels, the deferred APIs collapse to immediate static-key decrement or no-op validation.

## Dependencies
The header depends on `linux/jump_label.h` and `linux/workqueue.h`. It uses delayed work initialization and the `jump_label_update_timeout()` worker.

## Integration Points
It is used by subsystems that expose static-key switches to userspace or event-heavy paths. It extends the static key API without changing static-branch call sites.

## Risks
Delayed decrement means the branch may remain enabled briefly after the last user. Callers requiring immediate disable must flush. Fallback definitions have different runtime behavior because no delayed work exists when jump labels are disabled.

## Test/Build Signals
Build signals include `CONFIG_JUMP_LABEL` and non-jump-label builds. Runtime signals include workqueue execution, flush behavior, and rate-limited toggling tests that verify no excessive text patching occurs.
