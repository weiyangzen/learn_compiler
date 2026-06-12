# Research: sources/linux/kernel/jump_label.c

## Purpose
`jump_label.c` implements generic jump-label/static-key management: it sorts jump-table entries, tracks static-key reference counts, patches kernel text through architecture hooks, and keeps built-in and module jump-label users synchronized.

## Important APIs/Data Structures
- `jump_label_lock()` and `jump_label_unlock()` expose the global `jump_label_mutex`.
- `static_key_count()`, `static_key_slow_inc()`, `static_key_slow_dec()`, `static_key_enable()`, and `static_key_disable()` are the public slow-path controls for static keys.
- `struct jump_entry` tables are sorted by key and code address; relative architectures use `jump_label_swap()` to preserve relative fields while sorting.
- `struct static_key` stores either direct `jump_entry` pointers or a linked list of `struct static_key_mod`; low pointer bits encode branch type/link state.
- `struct static_key_deferred` plus `jump_label_rate_limit()` implements deferred decrement/rate limiting with delayed work.
- Module support uses `struct static_key_mod`, `jump_label_add_module()`, and `jump_label_del_module()`.

## Control Flow
Early boot calls `jump_label_init()`, which sorts the built-in `__jump_table`, rewrites static NOPs, marks init-text entries, and attaches each key to its first entry. `jump_label_init_ro()` later seals read-only-after-init keys so module entries can be patched and forgotten.

Runtime key transitions first adjust `key->enabled` with atomics. Transitions between disabled and enabled acquire CPU read locking and `jump_label_mutex`, then call `jump_label_update()`. That selects built-in, module-local, or linked-module entry lists and calls `__jump_label_update()`, which validates text and invokes `arch_jump_label_transform()` or batching hooks.

Module load notification sorts a module's jump entries, links entries for keys defined elsewhere, and patches entries whose current state differs from the initial state. Module unload removes linked entries and collapses single remaining links back to direct static-key pointers.

## Dependencies
- Core kernel synchronization: mutexes, CPU hotplug read lock, atomics, delayed work, RCU, and module notifiers.
- Architecture jump-label hooks: `arch_jump_label_transform()`, optional batching queue/apply hooks, and optional static transform hook.
- Linker symbols `__start___jump_table` and `__stop___jump_table`.
- Text-address helpers such as `kernel_text_address()`, `init_section_contains()`, `within_module_init()`, and module address lookup helpers.

## Integration Points
- Static-branch users in the kernel and modules call static-key APIs exported from this file.
- Text patching users can call `jump_label_text_reserved()` while holding `jump_label_mutex` to avoid overlapping jump-label patch sites.
- Module notifier priority is higher than tracepoints so static keys are wired before tracepoint users depend on them.
- Optional `CONFIG_STATIC_KEYS_SELFTEST` runs an early static-branch enable/disable smoke test.

## Risks
- Incorrect `key->enabled` transitions can leave code patched opposite to the logical key state; the code relies on special values such as `-1` for "enable in progress".
- Module entry list management uses pointer low bits and union fields; corrupt type bits can misinterpret direct pointers as linked lists.
- Patching init or exit text after it is unavailable is intentionally skipped, so callers must understand whether an entry can still execute.
- Allocation failure while adding module jump-label state warns that jump labels may not work correctly for that module.
- Architecture batching implementations must flush queued transforms reliably or leave stale instruction bytes.

## Test/Build Signals
- Built when `CONFIG_JUMP_LABEL` is enabled and depends on architecture jump-label support.
- `CONFIG_STATIC_KEYS_SELFTEST` exercises true and false static keys during early init.
- Runtime diagnostics include `WARN_ON_ONCE()` for refcount imbalance, invalid pointer/link state, and unsafe text patching.
- Module load/unload paths are covered indirectly by loading modules that contain static branches or use keys from other modules/built-in code.
