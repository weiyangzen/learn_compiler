# Research: sources/linux/tools/testing/selftests/drivers/net/psp_responder.c

## Purpose
This C helper is the remote responder used by `psp.py`. It accepts a control connection and data connections, optionally configures PSP Rx/Tx associations via YNL, exchanges SPI/key material over the data socket, and reports received byte counts to the Python test.

## Important APIs/data structures
Important structures are `opts`, `accept_cfg`, and global `psp_vers`. Core functions are `conn_setup_psp`, `run_session`, `spawn_server`, `run_responder`, `parse_cmd_opts`, and `psp_dev_set_ena`. It includes `ynl.h` and generated `psp-user.h`.

## Control flow
`main` parses `-p`, optional `-i`, opens the PSP YNL family, finds the requested PSP device, enables all supported PSP versions if needed, then enters `run_responder`. `run_session` polls server, control, and data sockets; control commands select clear/PSP accept mode, request byte counts, close data sockets, or exit. New PSP data sockets trigger Rx association, SPI/key send/receive, and Tx association setup.

## Dependencies
It depends on libc sockets/poll APIs, generated YNL PSP userspace bindings, the PSP generic netlink family, and IPv6 TCP listening. The Makefile or selftest build must produce the `psp_responder` binary deployed by `psp.py`.

## Integration points
The responder is the remote half of PSP association and data-path tests. It also temporarily enables PSP versions on the selected device and attempts to restore the original enable mask on exit.

## Risks
The command protocol is simple NUL-terminated byte strings and can warn on partial or unknown commands. A crash or forced exit may skip restoring PSP version enablement.

## Test/build signals
Return codes distinguish YNL open/setup failures, listen failures, and normal completion. `psp.py` captures stdout/stderr and includes them in kselftest diagnostics.
