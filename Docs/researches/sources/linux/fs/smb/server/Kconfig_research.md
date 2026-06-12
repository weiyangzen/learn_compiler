# Research: sources/linux/fs/smb/server/Kconfig

## Purpose
This Kconfig fragment exposes the kernel SMB3 server, optional SMB Direct, network-admin capability checking, and Kerberos 5 support. It defines the feature gates that determine which ksmbd objects and authentication/transport paths can be built.

## Important APIs/Data Structures
The primary symbols are `SMB_SERVER`, `SMB_SERVER_SMBDIRECT`, `SMB_SERVER_CHECK_CAP_NET_ADMIN`, and `SMB_SERVER_KERBEROS5`. `SMB_SERVER` is tristate and selects Unicode/NLS, crypto algorithms, ASN.1, OID registry, and CRC32 support. SMB Direct depends on RDMA/Infiniband support. Kerberos and capability checking default to enabled when the server is enabled.

## Control Flow
Kconfig has configuration-time flow rather than runtime flow. Enabling `SMB_SERVER` makes the `ksmbd` module or built-in object available. Enabling SMB Direct adds RDMA transport code. Enabling Kerberos changes authentication blob length and compiles Kerberos handling paths in authentication code.

## Dependencies
Core dependencies include `INET`, `MULTIUSER`, and `FILE_LOCKING`. Selected crypto dependencies line up with NTLM, SMB signing, SMB 3 encryption, and preauth integrity. The help text documents the userspace dependency on `ksmbd-tools`.

## Integration Points
The symbols drive `sources/linux/fs/smb/server/Makefile`, conditional code in `auth.c`, `connection.c`, and transport layers, and userspace IPC expectations. They also influence generated module naming: `ksmbd`.

## Risks
Missing selected crypto or ASN.1 dependencies would surface as link or runtime authentication failures. Enabling the server without the userspace daemon leaves configuration, login, share, and Kerberos requests unresolved. RDMA dependency combinations are constrained to avoid module/built-in mismatches.

## Test/Build Signals
Useful build signals are `CONFIG_SMB_SERVER=y`, `m`, and disabled builds, plus variants with and without `CONFIG_SMB_SERVER_SMBDIRECT` and `CONFIG_SMB_SERVER_KERBEROS5`. Runtime signals include server startup with ksmbd-tools, capability-gated start behavior, and SMB Direct availability only when configured.
