# Research: sources/linux/tools/bpf/bpftool/iter.c

## Purpose
`iter.c` implements `bpftool iter pin`, which loads a BPF iterator program from an object file, attaches it as an iterator link, and pins that link into bpffs. It optionally attaches the iterator to a specific map.

## Important APIs/Data Structures
- `do_pin()` is the main command implementation.
- `DECLARE_LIBBPF_OPTS(bpf_iter_attach_opts, iter_opts)` carries optional iterator link info.
- `union bpf_iter_link_info linfo` stores map-specific iterator attachment data.
- `map_parse_fd()` resolves the optional `map MAP` argument to a read-only map fd.
- `bpf_object__open()`, `bpf_object__load()`, `bpf_object__next_program()`, `bpf_program__attach_iter()`, and `bpf_link__pin()` perform the libbpf load/attach/pin sequence.

## Control Flow
`do_iter()` dispatches to `pin` or `help`. `do_pin()` requires `OBJ PATH`, optionally parses `map MAP`, opens and loads the object file, selects the first program in the object, attaches it as an iterator, ensures the destination bpffs mount exists through `mount_bpffs_for_file()`, pins the link, then destroys the temporary link object and closes the BPF object and optional map fd.

## Dependencies
The file depends on libbpf object and iterator attach APIs, map fd parsing from `common.c`/`map.c`, bpffs mounting from `common.c`, and command/output macros from `main.h`. Kernel support for BPF iterator programs and link pinning is required at runtime.

## Integration Points
`main.c` exposes the command as `iter`. `map.c` supplies map spec parsing for `map MAP`. `common.c` handles bpffs path checks and mount behavior. Pinned links created here can later be inspected or detached by `link.c`.

## Risks
The implementation attaches only the first program in the object, so multi-program objects rely on ordering. Optional arguments are parsed only for `map`; unexpected trailing arguments after one optional clause are not broadly extensible. The map fd is read-only, which is appropriate for selection but depends on iterator target requirements. If bpffs mounting is blocked or unavailable, pinning fails after the iterator was already attached and must be cleaned up correctly.

## Test/Build Signals
Build signals are libbpf iterator attach declarations and `union bpf_iter_link_info`. Runtime validation is `bpftool iter pin obj.o /sys/fs/bpf/name`, `bpftool iter pin obj.o /sys/fs/bpf/name map id <id>`, followed by `bpftool link show` or opening the pinned iterator path. Failure tests should cover missing object, object without programs, attach failure, invalid map spec, and blocked bpffs mount.
