# Research: sources/linux/fs/smb/client/Kconfig

## Purpose
This Kconfig file defines the CIFS/SMB client feature set. It selects protocol, crypto, key, DNS, ASN.1, Unicode, and netfs dependencies, then exposes optional features such as extended stats, insecure legacy dialects, SPNEGO upcalls, xattrs, POSIX extensions, debug, DFS, SWN witness, SMB Direct, FS-Cache, root filesystem, compression, and KUnit tests.

## Important APIs/Data Structures
- `config CIFS` is the main tristate for the SMB3/CIFS client and selects required subsystems.
- Feature booleans include `CIFS_STATS2`, `CIFS_ALLOW_INSECURE_LEGACY`, `CIFS_UPCALL`, `CIFS_XATTR`, `CIFS_POSIX`, `CIFS_DEBUG`, `CIFS_DEBUG2`, `CIFS_DEBUG_DUMP_KEYS`, `CIFS_DFS_UPCALL`, `CIFS_SWN_UPCALL`, `CIFS_NFSD_EXPORT`, `CIFS_SMB_DIRECT`, `CIFS_FSCACHE`, `CIFS_ROOT`, and `CIFS_COMPRESSION`.
- Test symbols include `SMB1_KUNIT_TESTS` under `if CIFS`.

## Control Flow
Kconfig first enables `CIFS` only when networking is available. Selecting `CIFS` pulls in crypto algorithms, key management, DNS resolver, ASN.1/OID support, NLS UCS2 utilities, and netfs support. Optional symbols then add feature-specific compile-time code paths and Makefile objects. The `if CIFS` block scopes transport/cache/root/compression/test options to client builds.

## Dependencies
Dependencies include `INET`, `NLS`, crypto symbols, `KEYS`, `DNS_RESOLVER`, `ASN1`, `OID_REGISTRY`, `NETFS_SUPPORT`, `KUNIT`, `FSCACHE`, `INFINIBAND`, `INFINIBAND_ADDR_TRANS`, and `IP_PNP`. Some options depend on other CIFS options, for example POSIX extensions depend on legacy support and xattrs.

## Integration Points
This file directly controls object inclusion in `fs/smb/client/Makefile`. The reports in this group map to selected symbols: `CIFS_UPCALL` builds `cifs_spnego.o`, `CIFS_SWN_UPCALL` builds `netlink.o cifs_swn.o`, debug symbols shape `cifs_debug.c`, compression affects proc display, and KUnit symbols add mapping tests.

## Risks
Defaults intentionally enable legacy dialect support and debugging, which affects security posture and module size. `CIFS_DEBUG_DUMP_KEYS` is explicitly unsafe because it exposes encryption keys. Feature combinations can be constrained by built-in/module dependencies, especially SMB Direct and FS-Cache.

## Test/Build Signals
Important build signals are `CONFIG_CIFS=y/m`, legacy disabled, upcall enabled/disabled, DFS/SWN enabled, SMB Direct dependency combinations, compression enabled, FS-Cache built-in/module combinations, and KUnit test selections. Runtime tests should verify that unavailable features compile out cleanly and enabled features create their expected code paths.
