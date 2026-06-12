# Research: sources/linux/net/ceph/Kconfig

## Purpose
Defines kernel configuration options for the shared Ceph client library used by CephFS and RBD.

## Important APIs and Data Structures
The key symbol is `CEPH_LIB`, a tristate library option. Auxiliary booleans are `CEPH_LIB_PRETTYDEBUG` for file:line debug output and `CEPH_LIB_USE_DNS_RESOLVER` for monitor hostname resolution via the kernel DNS resolver.

## Control Flow
Kconfig selection is declarative. Enabling `CEPH_LIB` pulls in required crypto, CRC, networking, and key-management support. Optional debug and DNS features become selectable only when the library is enabled.

## Dependencies
`CEPH_LIB` depends on `INET` and selects `CRC32`, `CRYPTO_AES`, `CRYPTO_CBC`, `CRYPTO_GCM`, `CRYPTO_KRB5`, `CRYPTO_LIB_SHA256`, `CRYPTO`, and `KEYS`. DNS resolver support selects `DNS_RESOLVER`.

## Integration Points
The symbol controls `obj-$(CONFIG_CEPH_LIB)` in the adjacent Makefile, causing `libceph.o` to be linked built-in or as a module. Higher-level CephFS and RBD options rely on this library.

## Risks
Crypto and keyring selections are mandatory for CephX and secure messenger modes; removing or weakening them would break authentication. `CEPH_LIB_PRETTYDEBUG` intentionally increases size and cost when debug call sites are active.

## Test/Build Signals
Build coverage should include `CEPH_LIB=n`, `m`, and `y`; debug and DNS variants; and configurations with CephFS/RBD consumers enabled to ensure selected crypto/key dependencies satisfy link requirements.
