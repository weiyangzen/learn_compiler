# Research: sources/linux/tools/bpf/bpftool/common.c

## Purpose
`common.c` provides shared bpftool utilities for diagnostics, BPF object pinning, fd resolution, bpffs/tracefs mounting, BPF object metadata lookup, kernel config reading, simple JSON data printing, and network-device/offload formatting. It is the support layer used by command files such as `map.c`, `link.c`, `iter.c`, and `main.c`.

## Important APIs/Data Structures
- Global output helpers: `p_err()` writes either JSON error objects or plain stderr; `p_info()` writes plain informational messages only.
- Mount helpers: `mount_tracefs()`, `mount_bpffs_for_file()`, and `create_and_mount_bpffs_dir()` wrap `mount()` setup through `mnt_fs()`.
- Pinned-object helpers: `open_obj_pinned()`, `open_obj_pinned_any()`, `do_pin_fd()`, and `do_pin_any()` centralize bpffs object open/pin behavior.
- Object and fd helpers: `get_fd_type()`, `get_fd_type_name()`, `get_fdinfo()`, `get_prog_full_name()`, `prog_parse_fd(s)()`, `map_parse_fd(s)()`, and `map_parse_fd_and_info()`.
- Discovery tables: `build_pinned_obj_table()` walks BPF filesystem mounts and populates a `struct hashmap` keyed by object id; `delete_pinned_obj_table()` frees the paths.
- Formatting helpers: `print_data_json()`, `print_hex_data_json()`, `print_dev_plain()`, `print_dev_json()`, `ifindex_to_arch()`, and `parse_u32_arg()`.
- Kernel config helpers: `read_kernel_config()` consumes `/boot/config-<release>` or `/proc/config.gz` with zlib and returns requested `CONFIG_*` values.

## Control Flow
The mount path checks whether a target is already bpffs/tracefs, validates or creates parent directories, honors `block_mount`, and mounts with private propagation. Pinning flows through `do_pin_any()`: parse a command-specific fd, call `do_pin_fd()`, mount bpffs if needed, call `bpf_obj_pin()`, then close.

Fd parsing accepts ids, names, tags, and pinned paths depending on object kind. Program and map name lookups iterate kernel ids, open fds, fetch info, compare metadata, grow the caller's fd array, and clean up on failure. Pinned-object table construction reads `/proc/mounts`, walks each `bpf` mount with `nftw()`, opens candidate files quietly, filters by fd type, gets object info, and appends the pinned path under the object id.

## Dependencies
This file depends on libbpf (`bpf_*`, `libbpf_num_possible_cpus()`, BTF APIs), zlib (`gzopen()`, `gzgets()`), Linux procfs/sysfs conventions, `hashmap` from libbpf, and shared declarations/globals from `main.h`. It also assumes `/proc/self/fd`, `/proc/self/fdinfo`, `/proc/mounts`, `/proc/self/ns/net`, `/sys/class/net`, and kernel config files are available when those features are used.

## Integration Points
`map.c` and `link.c` use the pinned table and fd parsing helpers. `iter.c` uses `mount_bpffs_for_file()` before pinning iterator links. `feature.c` uses `set_max_rlimit()` and `read_kernel_config()`. `main.c` owns global flags such as `json_output`, `block_mount`, `refs_table`, and `json_wtr` that shape behavior here.

## Risks
The memlock probe temporarily lowers `RLIMIT_MEMLOCK`; the comment relies on bpftool being single-threaded. `get_fd_type()` infers object type from `/proc/self/fd` symlink text, so kernel naming changes would affect it. Pinned-object table building opens arbitrary files under bpffs mounts and currently uses program-info layout for ids, so correctness depends on common id placement for supported object info. Mount helpers can create directories and perform mounts, making `--nomount` and error unwinding important.

## Test/Build Signals
Build signals are compile coverage with libbpf/zlib headers and feature macros for BFD-dependent offload architecture support. Runtime signals include successful `bpftool map show -f`, `bpftool link show -f`, pin/unpin flows on bpffs, `bpftool feature probe`, and map/program/link fd parsing by id/name/pinned path. JSON mode should emit structured errors and data arrays without corrupting surrounding JSON.
