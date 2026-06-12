# Research: sources/linux/net/9p/mod.c

## Purpose
This file is the 9P network core module entry point. It implements optional debug logging, dynamic transport registration and lookup, and module init/exit.

## Important APIs/data structures
- `p9_debug_level` and `_p9_debug()` exist when `CONFIG_NET_9P_DEBUG` is enabled.
- `v9fs_trans_list` stores registered `struct p9_trans_module` entries.
- `v9fs_register_trans()` and `v9fs_unregister_trans()` manage the transport list.
- `v9fs_get_trans_by_name()` finds or autoloads a named transport.
- `v9fs_get_default_trans()` selects a default transport.
- `v9fs_put_trans()` drops module references.

## Control flow
Transports register themselves into a spinlock-protected list. Lookup scans for a name and takes the module reference; if modules are enabled and the first scan fails, it requests `9p-<name>` and scans again. Default selection first prefers a registered transport marked default, then any registered transport, then tries a built-in preference list of names. Module init creates the client request cache, initializes error mappings, and logs installation. Exit destroys client state caches.

## Dependencies
The file depends on module infrastructure, request_module, spinlocks/lists, 9P client/error APIs, and transport module definitions.

## Integration points
Transport modules call the register/unregister APIs. `client.c` calls transport lookup during client creation and puts the transport during destroy. The v9fs filesystem relies on this core module being initialized.

## Risks
Transport lookup holds module references but list membership changes under a spinlock, so register/unregister must be balanced with client puts. Default transport preference can change behavior depending on which modules are already loaded. Debug logging is global and can be noisy.

## Test/build signals
Build with debug on/off. Runtime tests should register dummy or real transports, request named transports, verify autoload names, create clients with default transport selection, and unload after all clients are destroyed.
