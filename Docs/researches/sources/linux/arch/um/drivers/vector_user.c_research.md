# Research: sources/linux/arch/um/drivers/vector_user.c

## Purpose
- Implements the user-space side of UML's vector networking backend, including interface-spec parsing and host FD/socket setup for tap, raw, hybrid, Unix, VDE, and protocol-based transports.

## Important APIs/Data Structures
- Primary callable surface includes `create_tap_fd`, `create_raw_fd`, `strtofd`, `uml_raw_enable_qdisc_bypass`, `uml_raw_enable_vnet_headers`, `uml_tap_enable_vnet_headers`, `uml_vector_sendmsg`, `uml_vector_recvmsg`, `user_init_raw_fds`, `user_init_hybrid_fds`, `user_init_tap_fds`, `user_init_socket_fds`.
- Important constants/macros include `ID_GRE`, `ID_L2TPV3`, `ID_BESS`, `ID_MAX`, `TOKEN_IFNAME`, `TOKEN_SCRIPT`, `TRANS_RAW`, `TRANS_RAW_LEN`, `TRANS_FD`, `TRANS_FD_LEN`.

## Control Flow
- `uml_parse_vector_ifspec()` tokenizes the user-provided transport string into a small `arglist`, and `uml_vector_fetch_arg()` is then used by the transport-specific setup helpers.
- `uml_vector_user_open()` selects a backend such as tap, raw, VDE, Unix, fd, hybrid, GRE, L2TPv3, or BESS and funnels setup through helpers like `user_init_tap_fds()`, `user_init_raw_fds()`, `user_init_socket_fds()`, and `user_init_unix_fds()`.
- The open path also enables optional fast-path host features such as qdisc bypass or vnet headers, then returns a `vector_fds` bundle that the rest of the driver uses for RX/TX I/O.

## Dependencies
- It directly includes `stdbool.h`, `stdio.h`, `unistd.h`, `stdarg.h`, `errno.h`, `stddef.h`, `string.h`, `sys/ioctl.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- This file is the host-facing backend behind the vector UML network driver; it translates the parsed interface specification into host descriptors that higher-level UML net code consumes.
- It relies on the declarations in `vector_user.h` and the shared host wrappers from `os.h`/`um_malloc.h`, while also interfacing directly with host tun/tap, packet sockets, Unix sockets, and protocol sockets.
- The helper names and token constants make the transport surface stable for command-line setup and any higher-level driver code that constructs vector transport strings.

## Risks
- The parser mutates the input string in place, so callers must provide writable storage and avoid reusing the original text after tokenization.
- Most paths are thin wrappers over host sockets and ioctls, which makes error propagation, resource cleanup, and feature probing sensitive to host kernel behavior.
- Several backends combine separate RX and TX descriptors; any mismatch in addressing, vnet-header capability, or BPF attachment can produce asymmetric failures that are harder to diagnose.

## Test/Build Signals
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
