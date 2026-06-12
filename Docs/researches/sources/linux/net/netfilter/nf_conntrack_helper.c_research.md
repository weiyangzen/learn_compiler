# Research: sources/linux/net/netfilter/nf_conntrack_helper.c

## Purpose
`nf_conntrack_helper.c` is the core registry and lifecycle manager for conntrack helpers and NAT helper modules. It provides helper lookup, module reference handling, helper assignment to conntracks, expectation callback registration, helper logging, and bulk registration/unregistration support.

## Important APIs/Data Structures
- `nf_ct_helper_hash`, `nf_ct_helper_hsize`, and `nf_ct_helper_count` store registered `struct nf_conntrack_helper` entries in an RCU-protected hash table guarded by `nf_ct_helper_mutex` for writers.
- `nf_ct_nat_helpers` stores registered `struct nf_conntrack_nat_helper` entries under `nf_ct_nat_helpers_mutex`.
- `helper_hash()` hashes helper tuple selectors by L3 protocol, L4 protocol, and source port.
- Exported helper lookup/ref APIs: `__nf_conntrack_helper_find()`, `nf_conntrack_helper_try_module_get()`, `nf_conntrack_helper_put()`, `nf_nat_helper_try_module_get()`, and `nf_nat_helper_put()`.
- Helper extension APIs: `nf_ct_helper_ext_add()`, `__nf_ct_try_assign_helper()`, and `nf_ct_helper_destroy()`.
- Expectation callback APIs: `nf_ct_helper_expectfn_register()`, `nf_ct_helper_expectfn_unregister()`, `nf_ct_helper_expectfn_find_by_name()`, and `nf_ct_helper_expectfn_find_by_symbol()`.
- Registration APIs: `nf_conntrack_helper_register()`, `nf_conntrack_helper_unregister()`, `nf_ct_helper_init()`, `nf_conntrack_helpers_register()`, `nf_conntrack_helpers_unregister()`, `nf_nat_helper_register()`, and `nf_nat_helper_unregister()`.

## Control Flow
- Initialization sets the helper hash size, allocates the helper hash table, and initializes the NAT helper list. Finalization frees the hash table.
- Helper lookup scans registered helpers by name, L3 family compatibility, and L4 protocol. `nf_conntrack_helper_try_module_get()` can request an `nfct-helper-<name>` module if no helper is loaded, then pins both module and helper refcount.
- NAT helper lookup finds a NAT helper by the conntrack helper's `nat_mod_name`, optionally requests that NAT module, and pins its module reference.
- `__nf_ct_try_assign_helper()` copies a helper from a conntrack template to a new conntrack, adds the helper extension if needed, and prevents incompatible reassignment when an extension already exists.
- Helper unregistration removes the helper from the hash, synchronizes RCU readers, destroys expectations that point to that helper or assign-helper, and clears helper pointers from live conntracks.
- `nf_ct_helper_init()` fills a helper descriptor consistently, including protocol tuple, expectation policy, callback pointers, module owner, NAT module name, and port-specific helper name.

## Dependencies
- Conntrack core, extension, expectation, sequence-adjustment, logging, and L4 protocol infrastructure.
- RCU list/hash traversal and mutex synchronization primitives.
- Kernel module loading and reference counting for helper and NAT-helper modules.
- `nf_ct_alloc_hashtable()` and `nf_ct_iterate_destroy()` from conntrack internals.

## Integration Points
- Protocol-specific helpers such as H.323, IRC, and NetBIOS register through this file's exported APIs.
- Netlink helper changes use `__nf_conntrack_helper_find()` and helper `from_nlattr` callbacks.
- Expectation code uses registered expectation callbacks by name or symbol, including for userspace-created expectations.
- NAT helper modules register with `nf_nat_helper_register()` and are requested by helper NAT module names.
- `nf_ct_helper_log()` centralizes helper drop logging through `nf_log_packet()`.

## Risks
- Helper registration rejects conflicting names and overlapping tuple masks; weakening these checks would make automatic helper assignment ambiguous.
- Correct RCU and module-reference ordering is critical. A helper must not be freed while conntracks, expectations, or readers can still dereference it.
- `__nf_ct_try_assign_helper()` only allows helper reassignment when the existing helper has the same `help` callback because helper extension size cannot be changed.
- NAT helper loading temporarily drops RCU read lock and can race with module registration; callers must handle `-ENOENT` or retry behavior.
- `nf_nat_helper_put()` warns if the NAT helper disappeared, which indicates reference lifecycle corruption.

## Test/Build Signals
- Build coverage should include configurations with and without modules and NAT helper support.
- Runtime tests should register multiple helpers on default and non-default ports, reject conflicting registrations, assign helpers from templates, unregister helpers with live expectations, and verify expectations and helper pointers are cleaned up.
- Module-autoload behavior can be observed through `nfct-helper-<name>` and NAT helper module requests.
- Logging paths are exercised when protocol helpers drop malformed or unprocessable packets.
