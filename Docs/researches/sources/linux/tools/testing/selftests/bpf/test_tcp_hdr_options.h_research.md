# Research: sources/linux/tools/testing/selftests/bpf/test_tcp_hdr_options.h

## Purpose
This header defines shared constants, packed option formats, and BPF-side helpers for TCP header option selftests. It supports tests that parse, write, resend, and validate experimental TCP options through `bpf_sock_ops`.

## Important APIs/data structures
`struct bpf_test_option` is a packed option payload with flags, delayed-ACK setting, and random byte. `struct hdr_stg` tracks per-socket storage state such as active side, SYN resend, syncookie, and fastopen. `struct linum_err` stores an error line and code for user-space diagnostics. TCP flag and option constants define expected wire values. When `BPF_PROG_TEST_TCP_HDR_OPTIONS` is defined, `struct tcp_exprm_opt`, `struct tcp_opt`, the `lport_linum_map`, inline helpers `tcp_hdrlen()`, `skops_tcp_flags()`, `set_hdr_cb_flags()`, `clear_hdr_cb_flags()`, parse-all helpers, and `RET_CG_ERR()` are available to BPF programs.

## Control flow
The non-BPF part only defines data. Under the BPF macro, helper functions set or clear sock_ops callback flags for parse/write/parse-all TCP header option callbacks. `RET_CG_ERR()` records the current source line and error in `lport_linum_map`, clears callback flags, and returns `CG_ERR`.

## Dependencies
The BPF-only section assumes BPF C context with `SEC`, `bpf_sock_ops`, BPF map definition macros, `bpf_sock_ops_cb_flags_set()`, and `bpf_map_update_elem()`. The shared section assumes kernel integer types and TCP header definitions are available from including sources.

## Integration points
User-space and BPF TCP header option tests include this file to share option layout and diagnostic map values. The BPF-side `lport_linum_map` gives user-space a way to associate a local TCP port with the first failing line in the BPF program.

## Risks
Packed struct layout and flag bit positions are ABI-sensitive. The header conditionally defines a BPF map, so it must be included in only the intended BPF compilation units with the macro set. `RET_CG_ERR()` assumes a variable named `skops` exists in scope.

## Test/build signals
Build success of the TCP header option BPF object validates the macro environment and map definition. Runtime signal comes from callback return values, map-recorded `linum_err`, and user-space comparison of expected TCP option behavior.
