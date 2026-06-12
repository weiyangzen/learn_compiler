# Research: sources/linux/fs/smb/server/server.h

## Purpose
Defines global ksmbd server state, configuration fields, accessor prototypes, and control-work entry points used by the module lifecycle and request path.

## Important APIs/Data Structures
- Server state enum: starting up, running, resetting, and shutting down.
- Config string indices: NetBIOS name, server string, and work group.
- `struct ksmbd_server_config`: flags, state, signing policy, protocol bounds, ports/timeouts, fake filesystem capabilities, domain SID, authentication mechanisms, connection/request limits, config strings, durable-handle task, and interface binding flag.
- `extern struct ksmbd_server_config server_conf`.
- Config setter/getter prototypes and `ksmbd_server_running`/`ksmbd_server_configurable` inline state checks.
- `server_queue_ctrl_init_work` and `server_queue_ctrl_reset_work`.

## Control Flow
The header only provides state-check inline helpers. Runtime flow is implemented by `server.c`, which updates `server_conf.state` and services queued init/reset control work.

## Dependencies
- Includes `smbacl.h` for `struct smb_sid` in server configuration.
- Relies on `READ_ONCE` semantics in inline state checks.
- Consumers include server lifecycle, proc reporting, dialect initialization, and configuration paths.

## Integration Points
- `server.c` owns and mutates `server_conf`.
- `proc.c` reads server configuration for diagnostics.
- `smb2ops.c` reads flags and protocol capabilities while initializing dialect-specific connection values.
- IPC/configuration control paths call setters and queue init/reset work.

## Risks
- `server_conf` is a broad global contract; adding fields or changing meanings can affect transport, auth, dialect negotiation, proc output, and sysfs behavior.
- State checks are simple ordering gates and do not by themselves serialize configuration mutation.
- String fields are heap-owned and freed/replaced by server configuration code.

## Test/Build Signals
- Build catches changes to config fields used by server, proc, and dialect code.
- Runtime tests for configuration reload/reset, protocol negotiation, signing policy, and capability flags validate this header's contract.
