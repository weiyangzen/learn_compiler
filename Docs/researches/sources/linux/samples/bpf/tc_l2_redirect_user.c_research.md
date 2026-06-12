# Research: sources/linux/samples/bpf/tc_l2_redirect_user.c

## Purpose
- Small user-space helper that opens a pinned BPF array map and writes the tunnel interface index consumed by the tc L2 redirect programs.

## Important APIs/Data Structures
- `usage()` documents `-U <file>` for the pinned map path and `-i <ifindex>` for the interface index.
- `bpf_obj_get()` opens the pinned map from bpffs.
- `bpf_map_update_elem()` writes key `0` with the selected ifindex.

## Control Flow
- `main()` parses options, validates that both map path and ifindex were supplied, opens the pinned map, updates one array element, closes the fd, and returns the libbpf call result.
- Error paths print either usage text or the failing libbpf/system error before exiting non-zero.

## Dependencies
- Depends on libbpf's low-level `bpf.h` API and a pre-existing pinned array map.
- The map layout must match the kernel object's one-element integer `tun_iface` array.

## Integration Points
- Called by `tc_l2_redirect.sh` after creating the external `ipip` or `ip6tnl` device.
- Provides the user-space half of the tc sample's pinned-map control plane.

## Risks
- No map type or value-size validation is performed, so the wrong pinned path can produce update errors or unintended writes.
- `atoi()` gives minimal input validation for ifindex parsing.

## Test/Build Signals
- Success is exit status 0 with the map updated.
- Failure prints `bpf_obj_get(...)` or `bpf_map_update_elem` errors.
- Build signal is successful link against libbpf in the samples build.
