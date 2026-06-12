# Research: sources/linux/tools/bpf/bpftool/struct_ops.c

## Purpose
`struct_ops.c` implements `bpftool struct_ops`. It lists, dumps, registers, and unregisters BPF struct_ops maps, which let BPF programs implement kernel operation tables.

## Important APIs/Data Structures
Key helpers include `get_btf_vmlinux()`, `map_info_alloc()`, `get_next_struct_ops_map()`, `do_work_on_struct_ops()`, and command-specific callbacks. `struct res` counts maps and errors. The code relies on kernel BTF type IDs, `BPF_MAP_TYPE_STRUCT_OPS`, `btf_dumper`, and libbpf struct_ops attachment APIs.

## Control Flow
`do_struct_ops()` dispatches commands and frees cached kernel BTF afterward. Show/list searches all maps or a selected id/name and prints map ID, name, and kernel struct_ops type. Dump uses kernel BTF to pretty-print `bpf_map_info` and map value. Register opens and loads an object, attaches each struct_ops map, optionally pins links, and reports map/link IDs. Unregister deletes element zero from selected struct_ops maps.

## Dependencies
The file depends on libbpf, kernel BTF availability, JSON writer support, and bpftool common helpers for path handling, bpffs mounting, verifier log options, and command parsing.

## Integration Points
It links libbpf object loading with runtime kernel struct_ops registration. It also uses BTF dumping infrastructure shared by other bpftool commands.

## Risks
Kernel `struct bpf_map_info` can be larger than userspace headers, so dynamic BTF-sized allocation is required. Missing kernel BTF makes most operations fail. Register operations can partially succeed across multiple maps; link pinning adds filesystem failure cases. There is a duplicated `p_err("no struct_ops found...")` line in `do_search()`.

## Test/Build Signals
Builds with bpftool and libbpf. Runtime testing requires `CONFIG_DEBUG_INFO_BTF=y` and a kernel supporting struct_ops. Useful signals are `show`, `dump -j`, `register OBJ [LINK_DIR]`, and `unregister id|name`.
