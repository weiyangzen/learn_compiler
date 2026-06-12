# Research: sources/linux/net/ceph/ceph_common.c

## Purpose
Implements core libceph module support: feature reporting, option allocation/parsing/printing, client creation/destruction, session opening, fsid checks, and module init/exit.

## Important APIs and Data Structures
Public APIs include `libceph_compatible()`, `ceph_check_fsid()`, `ceph_compare_options()`, `ceph_parse_fsid()`, `ceph_alloc_options()`, `ceph_destroy_options()`, `ceph_parse_mon_ips()`, `ceph_parse_param()`, `ceph_print_client_options()`, `ceph_create_client()`, `ceph_destroy_client()`, `ceph_open_session()`, and `ceph_wait_for_latest_osdmap()`. Core structures are `struct ceph_options` and `struct ceph_client`.

## Control Flow
Option allocation initializes defaults and monitor address storage. Parameter parsing uses `fs_parameter_spec` tables for strings, flags, enums, and timeouts, including secret parsing from inline armor or kernel keyring. Client creation waits for randomness, initializes messenger, monitor client, and OSD client. Opening a session starts monitor auth and waits until monitor and OSD maps arrive or timeout/signal/error occurs. Module init brings up debugfs, crypto key type, messenger, and OSD client support in order.

## Dependencies
Depends on fs parser, keyrings, Ceph crypto, debugfs, messenger, monitor client, OSD client, CRUSH location helpers, and network namespace state.

## Integration Points
This is the main exported libceph surface for CephFS/RBD-like consumers. It owns module parameters and lifecycle hooks for the aggregate library object.

## Risks
Option comparison includes key material and monitor matching, so sharing decisions are sensitive. Timeout conversion rejects some zero/out-of-range values intentionally. Init unwind ordering must stay inverse of setup. Secrets must be destroyed with `ceph_crypto_key_destroy()`.

## Test/Build Signals
Strong signals are `CONFIG_CEPH_LIB` module load/unload, option parser coverage for every token, keyring and inline secret auth, session timeout/signal paths, fsid mismatch, client sharing comparison, and init failure injection for crypto/messenger/OSD setup.
