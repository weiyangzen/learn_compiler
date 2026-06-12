# Research: sources/linux/security/landlock/ruleset.h

## Purpose
Declares Landlock ruleset, rule, layer, and key structures plus inline access-mask helpers used by enforcement and syscall code.

## Important APIs and Data Structures
- `struct landlock_layer` stores one-based layer level and allowed access bits.
- `union landlock_key` stores an object pointer or raw data key.
- `enum landlock_key_type` distinguishes inode and network-port trees.
- `struct landlock_rule` stores RB node, key, and a flexible array of layers.
- `struct landlock_ruleset` stores inode and optional network RB roots, hierarchy pointer, refcount/lock/rule count/layer count, and per-layer handled masks.
- Inline helpers add/get filesystem, network, and scope masks and compute union masks.

## Control Flow
Callers create rulesets, add masks and rules, merge rulesets into domains, get/put references, look up rules, and initialize/unmask layer masks during enforcement.

## Dependencies
Depends on mutexes, RB trees, refcounts, workqueues, Landlock access and object headers, and INET conditional compilation.

## Integration Points
Used by every major Landlock component in this subset: `fs.c`, `net.c`, `cred.c`, `domain.c`, `audit.c`, and `setup.c` through blob consumers.

## Risks
The flexible array is shared with `work_free` through a union, so fields are context-sensitive during deferred free. Adding a new key type requires updating `ruleset.c` switch statements and build guards. Access-mask getters encode the initially-denied filesystem rights behavior.

## Test/Build Signals
Build with and without `CONFIG_INET`. Runtime signals include correct rule lookup and layer unmasking for filesystem and network policies.
