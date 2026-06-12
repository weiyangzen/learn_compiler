# Research: sources/linux/samples/bpf/xdp2skb_meta_kern.c

## Purpose
- BPF sample demonstrating transfer of metadata from XDP to tc by reserving metadata space in XDP and reading it later from `__sk_buff`.

## Important APIs/Data Structures
- `struct meta_info` stores the mark value passed between hooks.
- `_xdp_mark()` in `SEC("xdp_mark")` uses `bpf_xdp_adjust_meta()` and writes metadata before returning `XDP_PASS`.
- `_tc_mark()` in `SEC("tc_mark")` reads `ctx->data_meta`, validates bounds, and writes `ctx->mark`.

## Control Flow
- The XDP program reserves metadata space, verifies `data_meta` precedes `data`, stores a mark, and passes the packet up the stack.
- The tc program verifies metadata is present and sized, reads the mark, and sets the SKB mark for later routing/filtering.

## Dependencies
- Depends on XDP metadata support, tc clsact BPF, and helpers `bpf_xdp_adjust_meta()`.
- Requires both XDP and tc sections to be attached to the same packet path.

## Integration Points
- Attached by `xdp2skb_meta.sh`.
- Demonstrates the handoff boundary between XDP context and SKB/tc context.

## Risks
- Drivers or XDP modes without metadata support can reject or ignore metadata adjustment.
- Metadata layout must remain synchronized between XDP writer and tc reader.

## Test/Build Signals
- Build signal is BPF object verification for both section types.
- Runtime signal is tc-visible SKB marks on packets that traversed the XDP program.
