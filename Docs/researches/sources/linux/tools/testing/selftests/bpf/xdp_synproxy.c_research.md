# Research: sources/linux/tools/testing/selftests/bpf/xdp_synproxy.c

## Purpose
This userspace utility loads or configures an XDP/TC SYN proxy BPF program. It can attach a companion kernel BPF object to an interface, or update maps for an already loaded program ID with TCP option and port settings.

## Important APIs/data structures
- Global attachment state tracks `ifindex`, `attached_prog_id`, and whether the attachment is TC.
- Options include `--iface`, `--prog`, `--mss4`, `--mss6`, `--wscale`, `--ttl`, `--ports`, `--single`, and `--tc`.
- `syncookie_attach` opens `<argv0>_kern.bpf.o`, loads it, finds `syncookie_xdp` or `syncookie_tc`, and attaches with libbpf XDP or TC APIs.
- Map setup opens BPF maps by program ID and writes TCP option/port configuration.

## Control flow
Argument parsing requires exactly one of interface or program ID and either all TCP option fields or none. If an interface is supplied, the tool loads and attaches the companion object, records the program ID, and installs signal cleanup. It then opens the program's maps, updates configuration and allowed ports, and either exits after a single setup or waits until interrupted so cleanup can detach.

## Dependencies
The file depends on libbpf, BPF filesystem/program ID lookup support, a companion `xdp_synproxy_kern.bpf.o`, XDP or TC ingress attach support, valid network interfaces, and root privileges for program/map operations.

## Integration points
It is the userspace control plane for the XDP SYN proxy BPF sample/selftest. It bridges command-line configuration with BPF maps and attaches either at XDP or TC ingress.

## Risks
- Cleanup differs for XDP and TC and relies on stored program ID; external replacement can produce `EEXIST` or stale state.
- All TCP option arguments must be supplied together, which is easy to violate in automation.
- Companion object naming is derived from `argv0`, so wrappers or renamed binaries can break load.
- Port-list parsing and map updates need valid map names in the companion object.

## Test/build signals
Build signal is successful link against libbpf and availability of the companion BPF object. Runtime signals include successful attach, successful map FD discovery/update, no unexpected cleanup errors, and SYN proxy behavior on configured ports.
