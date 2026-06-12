# Research: sources/linux/kernel/utsname.c

## Purpose

`utsname.c` implements UTS namespace cloning, reference teardown, proc namespace operations, and initialization of the UTS namespace cache.

## Important APIs/Data Structures

- `copy_utsname()` returns the existing namespace or clones it for `CLONE_NEWUTS`.
- `clone_uts_ns()` allocates and initializes a new `struct uts_namespace`.
- `free_uts_ns()` removes and frees a namespace.
- `utsns_operations` supplies get/put/install/owner callbacks for proc namespace handling.
- `uts_ns_init()` creates the namespace cache and registers the initial UTS namespace in the namespace tree.

## Control Flow

Copying first takes a reference to the old namespace. If `CLONE_NEWUTS` is absent, it returns the old namespace. If cloning is requested, `clone_uts_ns()` increments the caller's UTS namespace ucount, allocates a namespace, initializes common namespace state, copies the old `name` under `uts_sem`, takes a user namespace reference, and adds it to the namespace tree. On failure it unwinds allocation and ucount state.

Install checks `CAP_SYS_ADMIN` in both the target UTS namespace's owner user namespace and the caller credential namespace, then swaps the namespace reference in `nsproxy`.

## Dependencies

The file depends on UTS structures, user namespaces and ucounts, namespace tree/common helpers, scheduler task locking, slab cache usercopy support, capabilities, and `uts_sem`.

## Integration Points

Clone/unshare paths call `copy_utsname()`. Proc namespace file operations use `utsns_operations`. Sysctl code in `utsname_sysctl.c` reads and writes the namespace-local `new_utsname` fields copied here.

## Risks

UTS name copying and sysctl writes must coordinate with `uts_sem`. Ucount increments enforce per-user namespace limits and must be decremented on all failure/free paths. Namespace installation must update references in the correct order to avoid leaks.

## Test/Build Signals

Runtime checks include cloning with and without `CLONE_NEWUTS`, namespace install permission failures, hostname isolation after clone, namespace tree add/remove behavior, and slab usercopy boundaries for the embedded `name` field.
