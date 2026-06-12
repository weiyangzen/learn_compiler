# Research: sources/linux/security/tomoyo/common.h

## Purpose
`common.h` is the shared TOMOYO contract. It defines policy syntax constants, operation indexes, request and ACL structures, namespace/profile/domain layout, function prototypes, and small inline helpers used by all TOMOYO implementation files. It is the main type map for understanding how TOMOYO moves from Linux security hooks to policy lookup, condition evaluation, audit logging, and policy management.

## Important APIs and Data Structures
- Constants define hard limits and encodings: `TOMOYO_HASH_BITS`, `TOMOYO_EXEC_TMPSIZE`, `TOMOYO_MAX_PROFILES`, `TOMOYO_MAX_ACL_GROUPS`, `TOMOYO_GC_IN_PROGRESS`, and `TOMOYO_RETRY_REQUEST`.
- Enumerations define all policy dimensions: condition operands, operation modes, policy list IDs, domain flags, group IDs, transition controls, ACL entry types, file/path/network/mount operation indexes, securityfs interface IDs, MAC indexes, categories, memory stat indexes, and profile preferences.
- `struct tomoyo_request_info` is the runtime request envelope. It carries domain, mode, profile, request type, matched ACL, object/exec context, and a union of operation-specific parameters.
- Interned names and match unions are represented by `struct tomoyo_path_info`, `struct tomoyo_name`, `struct tomoyo_name_union`, `struct tomoyo_number_union`, and `struct tomoyo_ipaddr_union`.
- Policy containers include `struct tomoyo_domain_info`, `struct tomoyo_policy_namespace`, `struct tomoyo_profile`, `struct tomoyo_group`, and member types for path, number, and address groups.
- ACL payloads include `struct tomoyo_path_acl`, `tomoyo_path_number_acl`, `tomoyo_mkdev_acl`, `tomoyo_path2_acl`, `tomoyo_mount_acl`, `tomoyo_env_acl`, network ACLs, and manual task transition ACLs.
- Condition state is represented by `struct tomoyo_condition`, `tomoyo_condition_element`, `tomoyo_argv`, and `tomoyo_envp`.
- `struct tomoyo_io_buffer` stores securityfs read/write callbacks, cursor state, buffers, queue slots, and GC registration state.
- Inline helpers cover policy SRCU locking, pid accessors, path comparison, reference drops (`tomoyo_put_name()`, `tomoyo_put_condition()`, `tomoyo_put_group()`), union equality, current TOMOYO task data, namespace lookup, and cookie-based list iteration.

## Control Flow
- Security hooks or TOMOYO check functions initialize `struct tomoyo_request_info`, fill the relevant parameter union, then call shared ACL and condition helpers declared here.
- Policy storage uses reference-counted/interned shared objects. Writers obtain names/groups/conditions, update domain or namespace lists, then drop temporary references; GC frees entries only after refcounts and readers allow it.
- Securityfs handlers use `struct tomoyo_io_buffer` callbacks and cursor fields to stream policy across partial reads while writers parse one normalized line at a time.
- Domain transitions use `struct tomoyo_execve`, `struct tomoyo_page_dump`, and condition argv/envp structures to evaluate exec path, arguments, environment, and optional transition preferences.

## Dependencies
- Includes many Linux kernel headers for credentials, paths, files, mounts, task security blobs, binary parameters, networking, sockets, lists, polling, and LSM hooks.
- Declares global variables implemented across this subset: `tomoyo_condition_list`, `tomoyo_domain_list`, `tomoyo_namespace_list`, `tomoyo_name_list`, `tomoyo_policy_lock`, `tomoyo_ss`, `tomoyo_kernel_domain`, `tomoyo_kernel_namespace`, memory counters, and TOMOYO string tables.
- Declares functions implemented by this group and adjacent TOMOYO files, including file, mount, env, group, condition, domain, memory, network, audit, realpath, and utility helpers.

## Integration Points
- Every C file in this TOMOYO subset includes `common.h`, making enum order and structure layouts ABI-like within the TOMOYO module.
- Operation-index tables in `common.c` and `file.c` depend on enum order matching policy text, logging text, and profile indexes.
- LSM hook files outside the listed subset call exported permission APIs declared here: file, path-number, path2, mkdev, mount, socket, env, and exec/domain transition checks.
- GC, policy readers, and policy writers all depend on the `is_deleted` and `TOMOYO_GC_IN_PROGRESS` conventions defined here.

## Risks
- Enum order is semantically significant. The header explicitly warns about some ordering, and many arrays use enum values as direct indexes.
- Packed ACL headers and pointer arithmetic after `struct tomoyo_condition` make layout changes high risk.
- `tomoyo_task()` computes from `task->security + tomoyo_blob_sizes.lbs_task`; it depends on LSM blob sizing and correct TOMOYO initialization.
- Refcount helpers only decrement; callers must pair them with successful get/commit functions and rely on GC for actual freeing.
- `list_for_each_cookie()` is used for resumable securityfs reads. Incorrect cursor state can skip, duplicate, or dereference invalid entries.

## Test and Build Signals
- Build signals include compiler coverage across all TOMOYO files, LSM blob size definitions, and availability of all prototypes declared here.
- Static checks should flag missing prototypes, enum/table size mismatches, sparse lock annotations, and pointer arithmetic warnings around condition packing.
- Runtime signals should include successful TOMOYO initialization, profile loading, policy read/write round trips, and no refcount/RCU warnings during policy deletion and GC.
