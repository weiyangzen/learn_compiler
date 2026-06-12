# Research: sources/linux/fs/smb/server/smb2ops.c

## Purpose
Defines dialect-specific SMB2/SMB3 server capability tables, operation vectors, command dispatch table, and tunable maximum I/O/credit setters.

## Important APIs/Data Structures
- `smb21_server_values`, `smb30_server_values`, `smb302_server_values`, and `smb311_server_values`: per-dialect protocol id, capabilities, I/O sizes, credits, lock constants, header sizes, and create-context sizes.
- `smb2_0_server_ops`, `smb3_0_server_ops`, and `smb3_11_server_ops`: function-pointer tables for command extraction, counters, response setup, signing, encryption, session/tcon lookup, and transform handling.
- `smb2_0_server_cmds`: SMB2 command id to handler dispatch table.
- Dialect initializers: `init_smb2_1_server`, `init_smb3_0_server`, `init_smb3_02_server`, and `init_smb3_11_server`.
- Tuners: `init_smb2_max_read_size`, `init_smb2_max_write_size`, `init_smb2_max_trans_size`, and `init_smb2_max_credits`.

## Control Flow
Dialect initialization assigns `conn->vals`, `conn->ops`, `conn->cmds`, `conn->max_cmds`, and signing algorithm. It then augments advertised capabilities from `server_conf.flags`, client capabilities, and dialect rules, such as leasing, directory leasing, encryption, multichannel, and persistent handles. SMB 3.1.1 also initializes the preauth session list. Size setter functions clamp I/O sizes and update all dialect value tables.

## Dependencies
- `glob.h`, `auth.h`, `connection.h`, `smb_common.h`, `server.h`, and `stats.h`.
- SMB2/SMB3 command handlers, signing/encryption key generation, transform encryption/decryption, response buffer setup, credit handling, session/tcon lookup, and counters.
- `server_conf` flags and client capability fields in `ksmbd_conn`.

## Integration Points
- Negotiation selects one initializer to configure a connection before `server.c` dispatches requests through `conn->ops` and `conn->cmds`.
- `smb2misc.c` uses dialect values for credit validation and large MTU behavior.
- Auth/signing/encryption code plugs into the operation vectors.
- Admin/tuning paths call max I/O and credit setters before or during server configuration.

## Risks
- Capability flags are stored in static value tables; mutating them per connection can leak enabled capabilities into later connections if not intended.
- SMB3 encryption enablement depends on both global flags and client capabilities; incorrect conditions can advertise unsupported or disabled encryption.
- Command dispatch table omissions become `STATUS_NOT_IMPLEMENTED` at runtime.
- Changing create-context sizes affects SMB2 create response layout and client compatibility.

## Test/Build Signals
- Build catches missing handler or operation symbols.
- Dialect negotiation tests should verify capabilities for SMB2.1, SMB3.0, SMB3.0.2, and SMB3.1.1 under different global flags and client caps.
- Signing/encryption tests validate the selected operation vectors and algorithms.
- Read/write/transaction size and credit tests validate the tuning functions and advertised limits.
