# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_diag.c

## Purpose
`mptcp_diag.c` is a diagnostic helper that queries inet_diag for MPTCP socket information or subflow information and prints parsed attributes. It supports dump-by-token and dump-by-subflow-address modes used by MPTCP diagnostic tests.

## Important APIs/Data Structures
- `struct params` stores CLI options for token, subflow address selection, and address family.
- Local `struct mptcp_info` mirrors MPTCP info attributes.
- MPTCP netlink attribute enums and subflow flags describe parsed nested attributes.
- Core functions include `send_query`, `recv_nlmsg`, `parse_nlmsg`, `print_info_msg`, `print_subflow_info`, `get_mptcpinfo`, and `get_subflow_info`.

## Control Flow
`main` parses options. Token mode builds an inet_diag request for `IPPROTO_MPTCP` with the token and prints matching MPTCP info. Subflow mode parses source/destination address text, queries TCP inet_diag sockets with MPTCP subflow extensions, and prints nested subflow attributes. Netlink receive loops parse messages until done or error.

## Dependencies
It depends on netlink sockets, inet_diag UAPI, MPTCP diag attribute support, address parsing, and kernel protocol constant `IPPROTO_MPTCP` when not provided by headers.

## Integration Points
Built by `mptcp/Makefile` as `mptcp_diag`. `diag.sh` calls it inside the test namespace and compares token output against `ss`.

## Risks
The file mirrors kernel-internal MPTCP attribute definitions, so drift from kernel headers can break parsing. Output format is consumed by shell text processing. Netlink error handling exits immediately through fatal helpers.

## Test/Build Signals
Build success produces `mptcp_diag`. Runtime success is printed token/subflow data that matches `ss`; failures exit nonzero with perror or usage diagnostics.
