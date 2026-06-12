# Research: sources/linux/tools/testing/selftests/drivers/net/psp.py

## Purpose
This Python suite tests PSP-capable network drivers. It verifies PSP device enumeration, key rotation, Rx/Tx association creation, socket-derived device matching, version mismatch handling, encrypted data transfer, bad-key behavior, MSS adjustment, stale-key handling, and netdevsim PSP re-registration with active associations.

## Important APIs/data structures
It uses `PSPFamily` netlink operations (`dev_get`, `dev_set`, `key_rotate`, `rx_assoc`, `tx_assoc`, `get_stats`) and `NetDrvEpEnv`. Helpers manage a control socket to `psp_responder`, data sockets, SPI/key exchange, careful nonblocking sends, output queue checks via `TIOCOUTQ`, and dynamic test builders for PSP/IP version combinations.

## Control flow
`main` deploys `psp_responder` on the remote host, opens a command connection, builds data-send cases for PSP versions 0-3 over IPv4/IPv6 plus MSS tests, and uses `ksft_run` with global case prefixes for device, association, data, and removal tests. Each PSP data test asks the responder to prepare a clear or PSP connection, exchanges keys, installs associations, transfers data, and verifies remote byte counts or queued-but-undelivered data.

## Dependencies
It depends on generated PSP YNL bindings exposed through `PSPFamily`, remote deployment of `psp_responder`, TCP connectivity, netdevsim for removal/reregistration tests, and the selftest Python harness.

## Integration points
The script integrates PSP generic netlink, socket file descriptors, remote responder behavior, endpoint network topology, and netdevsim debugfs `psp_rereg` behavior.

## Risks
Control and data socket sequencing is delicate; tests use ACK commands to keep responder state aligned. PSP version support is device-dependent, so many version cases can skip. Removal tests are deliberately limited to netdevsim.

## Test/build signals
Pass/fail/skip reporting is through `ksft_run` and `ksft_exit`. On responder failure the final block prints responder stdout/stderr for diagnosis.
