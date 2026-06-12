# Research: sources/linux/tools/testing/selftests/net/lib/py/netns.py

## Purpose
`netns.py` provides Python context managers for creating/deleting named network namespaces and temporarily entering an existing namespace in-process.

## Important APIs/Data Structures
- `NetNS` creates a namespace with a caller-supplied or random lowercase name and deletes it on context exit/destruction.
- `NetNSEnter` opens `/run/netns/<name>` and uses `setns()` to switch the current thread's network namespace, restoring the saved namespace on exit.
- `libc` is loaded through `ctypes.cdll.LoadLibrary('libc.so.6')`.

## Control Flow
`NetNS.__init__` calls `ip netns add`. `__enter__` returns the object and `__exit__` delegates to `__del__`. `NetNSEnter.__enter__` saves `/proc/thread-self/ns/net`, opens the target namespace, and calls `setns`; `__exit__` calls `setns` back to the saved descriptor.

## Dependencies
It depends on `iproute2`, `/run/netns`, Linux `setns(2)`, `ctypes`, and privileges to create or enter network namespaces.

## Integration Points
The module is re-exported by `lib/py/__init__.py`. `link_netns.py` uses both `NetNS` and `NetNSEnter` to create test namespaces and instantiate an rtnetlink YNL family from inside a namespace.

## Risks
`__del__` cleanup depends on object lifetime and can run during interpreter shutdown. `setns` return values are not checked, so failures may go unnoticed. Namespace deletion in `__del__` can raise if the namespace was already removed.

## Test/Build Signals
Runtime success is visible through namespace creation/deletion and commands that operate inside created namespaces. Failures surface as command wrapper exceptions from `ip`.
