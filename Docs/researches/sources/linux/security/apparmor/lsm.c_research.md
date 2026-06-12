# Research: sources/linux/security/apparmor/lsm.c

## Purpose
This file wires AppArmor into the Linux Security Module framework. It registers LSM hooks, manages AppArmor security blobs, exposes module/sysctl parameters, initializes built-in DFA policy state, manages path buffers, and dispatches kernel operations to class-specific AppArmor mediation.

## Important APIs/data structures
`apparmor_blob_sizes` defines credential, file, task, and socket blob sizes. `apparmor_hooks[]` maps LSM hook names to AppArmor functions. `aa_local_cache`, `aa_global_buffers`, `aa_get_buffer()`, and `aa_put_buffer()` implement reusable path buffers. Global parameters include profile mode, audit mode, hash/export flags, path max, lock policy, debug, syscall logging, and paranoid-load state. Built-in `nulldfa`, `stacksplitdfa`, and `nullpdb` seed the DFA engine.

## Control flow
Initialization calls `aa_setup_dfa_engine()`, allocates the root namespace, registers sysctls, preallocates buffers, labels the init task, registers hooks, configures audit, and marks AppArmor initialized. Credential hooks copy or release labels. Path, file, mount, ptrace, capability, procattr, rlimit, signal, userns, socket, Unix socket, secmark, and io_uring hooks obtain the relevant label, skip unconfined labels where appropriate, and dispatch to helper modules. Parameter setters enforce initialization and policy-admin/view capability checks. Buffer flow prefers per-CPU caches, falls back to a global list, and allocates with atomic or sleepable GFP flags as requested.

## Dependencies
The file includes many Linux subsystems: LSM hooks, module params, mm/mman, mount/namei, ptrace, sysctl, sysfs, audit, user namespaces, sockets, netfilter, zstd, and UAPI mount/LSM headers. AppArmor dependencies include audit, capability, cred, crypto, file, IPC, net, path, label, policy, namespace, procattr, mount, and secid interfaces.

## Integration points
This is the top-level integration point for the requested AppArmor subset. It calls `aa_path_perm()`, `aa_file_perm()`, `aa_capable()`, `aa_may_signal()`, `aa_task_setrlimit()`, mount helpers, network/socket helpers, procattr/domain helpers, secid conversion functions, and DFA unpacking. It also exports `apparmor_blob_sizes`, `apparmor_initialized`, `stacksplitdfa`, and `nullpdb` to other files.

## Risks
Hook code runs in varied contexts, including atomic paths, RCU sections, and locked socket callbacks; using sleeping label or buffer helpers in the wrong context can break kernels. Blob offsets must match all inline accessors. Unconfined fast paths must not skip object-label setup needed later. Module parameter setters are policy-control surfaces and must enforce capability checks after initialization. Buffer reserve growth and path_max handling affect mediation reliability.

## Test/build signals
Build signals include successful LSM registration with all configured optional hooks: audit, io_uring, network secmark, netfilter, sysctl, zstd, and IPv6. Runtime signals include boot initialization messages, correct labeling of init/current tasks, expected denials/audits across file, mount, signal, socket, ptrace, capability, procattr, rlimit, and userns operations, working `/sys/module/apparmor/parameters`, and clean failure path teardown if initialization fails.
