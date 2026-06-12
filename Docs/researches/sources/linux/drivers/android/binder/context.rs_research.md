# Research: sources/linux/drivers/android/binder/context.rs

## Purpose

This file implements Binder context management for the Rust Binder code. A context corresponds to a Binder device namespace such as `/dev/binder` or `/dev/hwbinder`, tracks the context manager node, and maintains the set of processes currently attached to that context.

## Important APIs/Data Structures

- `CONTEXTS` is a global `Mutex<ContextList>` created with `kernel::sync::global_lock!`; it holds every registered context.
- `ContextList` wraps `KVVec<Arc<Context>>`.
- `Context` contains a pinned `manager: Mutex<Manager>` plus the context `name`.
- `Manager` carries three critical fields: `node` for the context-manager Binder node, `uid` for the manager’s owner identity, and `all_procs` for attached processes.
- Key APIs are `Context::new`, `deregister`, `register_process`, `deregister_process`, `set_manager_node`, `unset_manager_node`, `get_manager_node`, `for_each_proc`, `get_all_procs`, and `get_procs_with_pid`.

## Control Flow

- `Context::new` clones the device name into a `CString`, initializes the pinned `Context`, and pushes it into the global `CONTEXTS` registry.
- Device unlink or teardown calls `deregister()`, which removes the exact `Arc<Context>` from the global list.
- Process attachment uses `register_process()`, which first verifies the process is bound to the same context and then appends it to `Manager::all_procs`.
- Process detachment uses `deregister_process()`, removes matching `Arc<Process>` values, and opportunistically shrinks the backing vector when capacity is far above live length.
- `set_manager_node()` enforces single-manager semantics, calls the Binder LSM hook, and preserves the historical manager euid constraint across manager re-registration.
- Read-side helpers either clone all contexts/processes into new `KVVec`s or iterate in place while holding the manager lock.

## Dependencies

- Kernel Rust synchronization and allocation types: `Arc`, `Mutex`, `KVVec`, `CString`, and `Kuid`.
- Binder-local types: `BinderError`, `NodeRef`, and `Process`.
- Security integration through `security::binder_set_context_mgr`.

## Integration Points

- Device initialization code can create one `Context` per Binder device node and later remove it with `deregister()`.
- Process lifecycle code integrates through `register_process()` and `deregister_process()` to keep per-context process enumeration accurate.
- Context-manager lookup for handle zero or equivalent “manager” routing depends on `get_manager_node()`.
- Administrative/debug features can enumerate contexts and bound processes through `get_all_contexts()`, `get_all_procs()`, and `get_procs_with_pid()`.

## Risks

- Correctness depends on `Arc::ptr_eq` identity checks. If callers accidentally mix logically equivalent but distinct context/process objects, registration and deregistration will fail or silently no-op.
- The manager uid rule is sticky by design. Once a uid has owned the context manager, later attempts from a different euid fail with `EPERM`, which can surprise tests that recreate managers under different credentials.
- `for_each_proc()` executes caller-supplied code while the manager lock is held, so any callback that tries to re-enter context APIs or grab conflicting locks could deadlock.

## Test/Build Signals

- Build signal: the file is small and strongly typed; interface drift in `Process`, `NodeRef`, or security hooks should surface during compilation.
- Behavioral signal: creating multiple contexts, registering processes, and querying by pid should preserve stable clones rather than borrowed references.
- Behavioral signal: a second call to `set_manager_node()` should return `EBUSY`, and a manager change under a different euid should return `EPERM`.
- Resource signal: repeated process attach/detach cycles should not grow `all_procs` unbounded because of the conservative shrink logic.
