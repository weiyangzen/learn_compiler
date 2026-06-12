# Research: sources/linux/net/netfilter/nf_sockopt.c

## Purpose
`nf_sockopt.c` implements the netfilter socket option dispatch registry. Netfilter modules register protocol-family-specific get and set option ranges, and calls to `nf_setsockopt()` or `nf_getsockopt()` locate the owning module and invoke its callbacks.

## Important APIs/Data Structures
- `static DEFINE_MUTEX(nf_sockopt_mutex)` serializes registry mutation and lookup because sockopt registration and calls occur from user context and callbacks may sleep.
- `static LIST_HEAD(nf_sockopts)` stores registered `struct nf_sockopt_ops` ranges.
- `overlap()` tests exclusive numeric ranges for conflicts.
- `nf_register_sockopt()` validates that no existing registration for the same protocol family overlaps either set or get ranges, then appends the registration.
- `nf_unregister_sockopt()` removes a registration.
- `nf_sockopt_find()` locates the handler for a protocol family and option number, taking a module reference before returning the operation.
- `nf_setsockopt()` and `nf_getsockopt()` are exported dispatchers that call the registered `set` or `get` callback and then release the module reference.

## Control Flow
Registration takes the mutex, scans all existing entries, and rejects any same-protocol-family overlap in either set or get ranges with `-EBUSY`. If no conflict exists, it adds the caller-provided operation structure to the list.

Lookup takes the mutex and walks the list for a matching protocol family. For each candidate, it first attempts `try_module_get()` on the owner. It then checks either the get range or set range depending on the caller. If the option is in range, it returns the operation with the module reference held. If the option is outside the range, it drops the temporary module reference and continues. Failure returns `-ENOPROTOOPT`.

The public set/get functions perform lookup, return lookup errors directly, call the matching callback, and always `module_put()` the owner after callback completion.

## Dependencies
The implementation depends on kernel list APIs, mutexes, module reference counting, socket structures, and the `struct nf_sockopt_ops` definition from netfilter internals. It uses `sockptr_t` for set-option user/kernel pointer abstraction and a raw `char __user *` plus length pointer for get-option callbacks.

## Integration Points
- Netfilter modules call `nf_register_sockopt()` and `nf_unregister_sockopt()` to expose legacy socket-option control surfaces.
- Protocol stack sockopt handlers call `nf_setsockopt()` or `nf_getsockopt()` after deciding the option belongs to netfilter for the protocol family.
- Module ownership in `struct nf_sockopt_ops` protects callback code while a get or set operation executes.

## Risks
The registry stores caller-owned `struct nf_sockopt_ops` objects, so unregister must not race with active callback use; module references prevent code unload after lookup but list removal discipline remains important. Range endpoints are exclusive, so callers must register `optmax` one past the last supported value. `nf_sockopt_find()` takes a module reference before range testing for each protocol-family match, which is safe but requires the out-of-range path to always drop the reference. The same mutex is held only during lookup, not during callbacks, which avoids sleeping under the registry lock but means callbacks must tolerate concurrent unregister conventions enforced by module lifetime.

## Test/Build Signals
This file builds with core netfilter support and exports the sockopt registry symbols. Useful tests include overlapping set ranges, overlapping get ranges, non-overlapping adjacent exclusive ranges, unknown protocol families, unknown option numbers, module owner reference failure, and successful get/set dispatch that releases module references after callback completion. The debug log prefix `nf_sock overlap` is the primary registration conflict signal.
