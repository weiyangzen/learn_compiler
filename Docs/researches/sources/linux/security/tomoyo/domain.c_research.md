# Research: sources/linux/security/tomoyo/domain.c

## Purpose
`domain.c` manages TOMOYO domains, namespace assignment, transition controls, aggregators, domain-policy updates, and exec-time domain transitions. It provides the central ACL lookup function used by enforcement checks and implements the transition logic that decides which domain a task enters after `execve()`.

## Important APIs and Data Structures
- `struct tomoyo_domain_info tomoyo_kernel_domain` is the initial domain; `LIST_HEAD(tomoyo_domain_list)` stores all domains.
- `tomoyo_update_policy()` updates namespace-level exception-policy lists by deduplicating, deleting, or committing `struct tomoyo_acl_head` entries.
- `tomoyo_update_domain()` updates per-domain ACL lists, parses optional conditions, validates transition preferences, merges duplicate permission bitsets when supported, and commits new ACL entries.
- `tomoyo_check_acl()` scans the current domain ACL list and enabled `acl_group` lists for a matching ACL and condition.
- `tomoyo_write_transition_control()` and `tomoyo_write_aggregator()` parse exception-policy directives into `struct tomoyo_transition_control` and `struct tomoyo_aggregator`.
- `tomoyo_assign_namespace()` and `tomoyo_assign_domain()` allocate namespaces/domains, initialize list heads, assign profiles/groups, and maintain interned domain names.
- `tomoyo_find_next_domain()` is the exec transition driver.
- `tomoyo_dump_page()` exposes exec argv/envp pages to condition and environment checks.

## Control Flow
- Policy writers call `tomoyo_update_policy()` for exception lists and `tomoyo_update_domain()` for domain ACL lists. Both run under `tomoyo_policy_lock` while callers hold TOMOYO's SRCU read lock.
- Permission checks call `tomoyo_check_acl()` with a type-specific matcher. The function scans the domain ACL list first, then each `use_group` ACL group bit enabled in the domain, and sets `r->granted` and `r->matched_acl`.
- During exec, `tomoyo_find_next_domain()` allocates `struct tomoyo_execve`, resolves the executable path, applies the first matching aggregator, checks execute permission, honors a matched ACL's transition preference, otherwise evaluates transition-control policy, assigns the resulting domain, updates the current task TOMOYO blob, and then checks environment-variable policy.
- Transition controls are resolved in enum order, with `no_reset` suppressing `reset` checks and `no_initialize` suppressing `initialize` checks when matched.
- `tomoyo_assign_domain()` avoids cross-namespace automatic creation during transition and refuses transition to domains whose profile is not created after policy load.

## Dependencies
- Depends on `common.h` for all domain, namespace, ACL, condition, request, and exec structures.
- Calls string/path validation and interning helpers, profile/mode helpers, audit/stat helpers, `tomoyo_execute_permission()`, `tomoyo_env_perm()`, `tomoyo_condition()`, and realpath helpers.
- Uses Linux binfmt, slab, SRCU/RCU list traversal, task security blob access, path handling, and `get_user_pages_remote()`/`kmap_local_page()` for argv/envp page dumping.

## Integration Points
- File execution checks in `file.c` feed matched execute ACL and transition data back into this exec transition path.
- Conditions in `condition.c` use `tomoyo_dump_page()` and `struct tomoyo_execve` created here.
- Memory initialization in `memory.c` creates the kernel namespace/domain and links them to `tomoyo_domain_list`.
- `common.c` uses domain assignment/deletion and domain policy update paths for securityfs policy management.
- GC in `gc.c` frees deleted domains only after task references and securityfs cursors are gone.

## Risks
- Exec domain assignment updates the current task's TOMOYO domain before the environment check; error paths must keep `old_domain_info` and refcounts consistent.
- Domain transition preference is accepted only on single `file execute` ACLs. Allowing it on other entries would make policy semantics ambiguous.
- Aggregator matching picks the first matching entry; ordering and pattern breadth can change transition domains.
- Automatic domain creation is constrained around namespaces and profiles. Relaxing those checks can transition tasks into domains without valid profile semantics.
- `tomoyo_dump_page()` reads exec argument pages during exec; MMU and non-MMU paths must both preserve the same encoded input semantics.

## Test and Build Signals
- Exec tests should cover normal child transition, keep/reset/initialize/parent/explicit transition preferences, aggregator rewrite, undefined destination behavior in learning/permissive/enforcing modes, and environment checks after transition.
- Policy tests should add/delete transition controls and aggregators, duplicate ACLs, ACL groups, and conditional execute ACLs.
- Build/static signals include SRCU lock annotation correctness and successful builds for MMU and non-MMU page-dump branches.
