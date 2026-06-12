# Research: sources/linux/samples/bpf/xdp2skb_meta.sh

## Purpose
- Operational helper script for attaching, listing, and flushing the XDP-to-SKB metadata sample's XDP and tc programs on an interface.

## Important APIs/Data Structures
- `usage()`, `err()`, and `info()` provide the command-line interface and logging.
- `_call_cmd()`, `call_tc()`, `call_tc_allow_fail()`, and `call_ip()` wrap command execution with optional dry-run/debug behavior.
- `list_tc()` and `list_xdp()` inspect current attachments.
- `flush_tc()` and `flush_xdp()` remove existing qdiscs or XDP programs.
- `attach_tc_mark()` and `attach_xdp_mark()` attach the `tc_mark` and `xdp_mark` sections from the BPF object.

## Control Flow
- The script parses operation flags, resolves interface/object settings, then dispatches to list, flush, or attach helpers.
- Attach mode ensures tc clsact exists, installs a direct-action tc filter, and attaches the XDP program with `ip link set ... xdp obj`.
- Flush mode removes existing tc and XDP state while tolerating absent entries where appropriate.

## Dependencies
- Requires privileged `ip` and `tc`, an existing network interface, and a built `xdp2skb_meta_kern.o` object.
- Depends on XDP metadata support and tc access to `skb->mark`.

## Integration Points
- Script counterpart to `xdp2skb_meta_kern.c`.
- Bridges XDP metadata written before `XDP_PASS` to a tc program that reads metadata from SKB context.

## Risks
- Attaching or flushing changes live interface packet processing.
- Driver/generic XDP mode differences and missing metadata support can change behavior.

## Test/Build Signals
- List commands show XDP/tc attachment state.
- Attach success is zero exit from `ip`/`tc`; runtime behavior is visible as packet marks in tc/network tooling.
