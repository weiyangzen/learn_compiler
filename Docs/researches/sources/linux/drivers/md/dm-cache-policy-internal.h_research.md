# Research: sources/linux/drivers/md/dm-cache-policy-internal.h

## Purpose
`dm-cache-policy-internal.h` provides internal convenience wrappers around the cache policy vtable and shared utility helpers for policy implementations and the dm-cache core. It also declares the policy creation/destruction and introspection functions implemented by the policy registry.

## Important APIs and Data Structures
Inline wrappers include `policy_lookup`, `policy_lookup_with_work`, `policy_get_background_work`, `policy_complete_background_work`, `policy_set_dirty`, `policy_clear_dirty`, `policy_load_mapping`, `policy_invalidate_mapping`, `policy_get_hint`, `policy_residency`, `policy_tick`, `policy_emit_config_values`, `policy_set_config_value`, and `policy_allow_migrations`. Utility helpers include `bitset_size_in_bytes`, `alloc_bitset`, `clear_bitset`, and `free_bitset`. Non-inline declarations cover `dm_cache_policy_create`, `dm_cache_policy_destroy`, `dm_cache_policy_get_name`, `dm_cache_policy_get_version`, and `dm_cache_policy_get_hint_size`.

## Control Flow
Most wrappers directly dispatch into the policy vtable. Optional methods have defaults: `policy_lookup_with_work` falls back to `lookup`, `policy_get_hint` returns zero, `policy_tick` is a no-op, config emission emits `0`, and unknown config values return `-EINVAL`. The bitset helpers allocate zeroed vmalloc-backed bitsets sized by number of entries.

## Dependencies
The header includes `<linux/vmalloc.h>` and `dm-cache-policy.h`. It depends on dm helpers such as `dm_div_up`, `BITS_PER_LONG`, `DMEMIT`, and normal kernel memory functions.

## Integration Points
The dm-cache core should use these wrappers instead of calling policy function pointers directly so optional operations behave consistently. SMQ uses the bitset helpers for per-tick hit tracking, and metadata uses policy introspection and hint access.

## Risks
Wrappers assume required vtable entries are non-null; only documented optional hooks are guarded. The fallback for `policy_lookup_with_work` passes `NULL` for `background_queued`, so policies must tolerate that path in their `lookup` implementation. `policy_emit_config_values` temporarily restores `sz_ptr` if no policy hook exists, which callers rely on for stable status output.

## Test and Build Signals
Build signals are inline compatibility with all policy implementations and callers. Tests should verify optional-hook fallbacks, config status formatting, bitset allocation sizing, and policy create/destroy reference handling through the registry.
