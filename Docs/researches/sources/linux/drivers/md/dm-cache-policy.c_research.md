# Research: sources/linux/drivers/md/dm-cache-policy.c

## Purpose
`dm-cache-policy.c` implements the registry for dm-cache policy types. It lets policy modules register by name, supports module autoloading for unknown names, creates policy instances, and releases module references when policies are destroyed.

## Important APIs and Data Structures
The exported API includes `dm_cache_policy_register`, `dm_cache_policy_unregister`, `dm_cache_policy_create`, `dm_cache_policy_destroy`, `dm_cache_policy_get_name`, `dm_cache_policy_get_version`, and `dm_cache_policy_get_hint_size`. The file maintains a global `register_list` protected by `register_lock`. Registered objects are `struct dm_cache_policy_type` instances from `dm-cache-policy.h`, including name, version, real alias pointer, hint size, owner module, and create function.

## Control Flow
Registration validates hint size, rejects duplicate names under the spinlock, and links the type. Creation looks up the type, attempts `request_module("dm-cache-%s", name)` if absent, takes a module reference with `try_module_get`, calls the type's create function, and stores the policy type in `policy.private`. Destruction calls the policy's destroy method and drops the module reference. Name lookup returns `real->name` for aliases such as `default`.

## Dependencies
The file includes `dm-cache-policy-internal.h`, local `dm.h`, and kernel module/slab facilities. It depends on Device Mapper logging macros and Linux list/spinlock primitives.

## Integration Points
SMQ registers `smq`, `mq`, `cleaner`, and `default` policy types through this registry. The dm-cache target asks this registry to create a policy from the target table's policy name and later uses the introspection functions for metadata hint compatibility and status output.

## Risks
The registry stores policy type pointers supplied by modules, so module reference handling must match create/destroy lifetime. Duplicate names are rejected, but unregister assumes the type is present. Hint sizes other than zero or four bytes are rejected, which limits future policy extensions until the metadata format changes. A policy create failure must drop the module reference; this file handles that path.

## Test and Build Signals
Build signals include exported symbols resolving for policy modules and module autoload names matching `dm-cache-<policy>`. Tests should cover duplicate registration, invalid hint size rejection, successful alias name resolution, create failure reference cleanup, unknown policy errors, module autoload, and unregister during module exit.
