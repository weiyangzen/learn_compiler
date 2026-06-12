# Research: sources/linux/kernel/static_call_inline.c

## Purpose
`static_call_inline.c` initializes and updates inline static-call sites. It sorts call-site metadata, associates sites with static-call keys, patches call or jump instructions through architecture hooks, and tracks module call sites when module support is enabled.

## Important APIs/data structures
- `static_call_initialized` tracks initialization and forced reinitialization state.
- `static_call_force_reinit()` allows another early user to request reinitialization before `early_initcall()`.
- `__static_call_update()` changes a key's target function, patches the trampoline, and patches eligible call sites.
- `struct static_call_site` entries encode relative site address and key plus flags such as init-only and tail-call.
- `struct static_call_mod` chains module site ranges for a key.
- `static_call_text_reserved()` reports text ranges occupied by static-call patch sites.
- Optional `CONFIG_STATIC_CALL_SELFTEST` defines `sc_selftest`.

## Control flow
Initialization sorts built-in site entries by key, marks init-section sites, stores the first built-in site range directly in the key, and transforms each site to the key's current function. Updates take CPU hotplug read locking and `static_call_mutex`, update `key->func`, patch the trampoline, then walk built-in and module site ranges for that key. Module notifier callbacks fix unresolved module keys on `MODULE_STATE_COMING` and remove module records on `MODULE_STATE_GOING`.

## Dependencies
The file depends on linker-provided static-call sections, sorting, modules, CPU hotplug read locks, slab allocation, kernel text validation, and architecture hooks such as `arch_static_call_transform()` and instruction-size definitions.

## Integration points
Static-call users call `static_call_update()` through the public API, which reaches `__static_call_update()`. Module loading integrates through a module notifier. Text patching users query `static_call_text_reserved()` to avoid conflicting modifications.

## Risks
Incorrect relative address/key fixups would patch the wrong instruction. Init-section filtering prevents patching code that should no longer run after boot. Module allocation failures can leave a key without module records. The local source has duplicated function declaration text in `__static_call_init()` and a duplicated `static_call_del_module(mod)` call in the module notifier; the former is a build-breaking signal in this local tree.

## Test/build signals
`early_initcall(static_call_init)` performs core initialization and calls `BUG()` on allocation failure. `CONFIG_MODULES` exercises module notifier paths. `CONFIG_STATIC_CALL_SELFTEST` updates a test static call across multiple targets and warns if results differ from expectations.
