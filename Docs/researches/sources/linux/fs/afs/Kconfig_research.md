# Research: sources/linux/fs/afs/Kconfig

## Purpose
Defines build configuration for the in-kernel AFS client and its optional debugging/cache support.

## Important APIs/data structures
- `config AFS_FS` is a tristate Andrew File System client option.
- It depends on `INET` and selects `AF_RXRPC`, `DNS_RESOLVER`, `NETFS_SUPPORT`, and `CRYPTO_KRB5`.
- `AFS_DEBUG`, `AFS_FSCACHE`, and `AFS_DEBUG_CURSOR` are optional feature/debug toggles.

## Control flow
Declarative Kconfig rules enable required network, DNS, netfs, and Kerberos infrastructure when AFS is selected. Optional symbols compile extra debugging or fscache integration.

## Dependencies
Requires networking and RxRPC support. The security files in this subset rely on Kerberos/RxRPC features selected here.

## Integration points
The AFS Makefile uses `CONFIG_AFS_FS` to build `kafs.o` and `CONFIG_PROC_FS` for proc support.

## Risks
The help text still describes read-only unsecured access, while the source list contains newer security and write-capable infrastructure elsewhere; documentation/config wording may lag implementation. `AFS_FSCACHE` has compound built-in/module dependency constraints.

## Test/build signals
Config matrix should cover `AFS_FS=n/m/y`, debug toggles, fscache compatibility, and successful link of `kafs.o` with selected dependencies.
