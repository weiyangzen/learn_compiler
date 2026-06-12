# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_tx.c

## Purpose
This is a minimal XDP transmit fixture. It returns `XDP_TX` for every packet.

## Important APIs/Data Structures
The only entry point is `xdp_tx(struct xdp_md *xdp)` in `SEC("xdp")`. There are no maps, helper calls, or custom data structures.

## Control Flow
The program ignores the XDP context and immediately returns `XDP_TX`.

## Dependencies
It depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, XDP action constants, and a GPL license section.

## Integration Points
Selftests use this object to verify XDP_TX attach and packet reflection behavior without additional packet parsing.

## Risks
All observable behavior depends on driver or generic XDP support for `XDP_TX`. The program itself has no internal failure paths.

## Test/Build Signals
Build should produce one XDP program. Runtime signal is that every received packet is transmitted back through the ingress interface path.
