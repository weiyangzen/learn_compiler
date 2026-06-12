# Research: sources/linux/samples/bpf/xdp_fwd_user.c

## Purpose
- User-space loader for the XDP forwarding sample, attaching the forwarding program to one or more interfaces and managing devmap entries.

## Important APIs/Data Structures
- `do_attach()` attaches an XDP program and updates the devmap for an ifindex.
- `do_detach()` removes the XDP program from an interface after checking expected attachment state.
- `usage()` documents native, generic, skb, force, and detach options.
- `main()` parses interfaces/options, loads the BPF object, chooses `xdp_fwd` or `xdp_fwd_direct`, and attaches/detaches.

## Control Flow
- Attach mode loads the BPF object, obtains program and map fds, resolves each interface, attaches XDP, and adds each interface to the tx devmap.
- Detach mode iterates interfaces and removes the XDP program according to selected flags.
- Errors abort the sequence with diagnostics.

## Dependencies
- Depends on libbpf, XDP attach APIs, ifindex/name resolution, and the `xdp_fwd_kern.o` object.
- Requires root privileges and XDP-capable interfaces.

## Integration Points
- Control plane for `xdp_fwd_kern.c`.
- Populates the devmap that the kernel program uses for `bpf_redirect_map()`.

## Risks
- Attaching to multiple interfaces can leave partial state if a later attach fails.
- Force mode can replace an existing XDP program on a live interface.

## Test/Build Signals
- Successful attach prints or returns without errors and leaves XDP programs visible via `ip link`.
- Detach success is no program remaining for the chosen mode on the requested interfaces.
