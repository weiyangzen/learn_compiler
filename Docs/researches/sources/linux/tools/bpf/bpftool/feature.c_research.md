# Research: sources/linux/tools/bpf/bpftool/feature.c

## Purpose
`feature.c` implements `bpftool feature`, including kernel/device capability probing and listing built-in libbpf names for program, map, attach, link, and helper types. It can emit human-readable text, JSON, or C preprocessor macro definitions.

## Important APIs/Data Structures
- `enum probe_component` distinguishes unspecified, kernel, and device-targeted probes.
- `helper_name[]` maps `enum bpf_func_id` values to `bpf_*` helper names via `__BPF_FUNC_MAPPER`.
- Output helpers include `print_bool_feature()`, `print_kernel_option()`, `print_start_section()`, and `print_end_section()`.
- Probe helpers include `probe_bpf_syscall()`, `probe_prog_type()`, `probe_map_type()`, `probe_helpers_for_progtype()`, and misc ISA/limit probes.
- Section orchestrators include `section_system_config()`, `section_syscall_config()`, `section_program_types()`, `section_map_types()`, `section_helpers()`, and `section_misc()`.
- `handle_perms()` checks or drops capabilities when compiled with libcap; otherwise it approximates by requiring effective root for full probing.

## Control Flow
`do_feature()` dispatches to `probe`, `list_builtins`, or `help`. `do_probe()` parses `kernel`, `dev NAME`, `full`, `macros`, `prefix`, and `unprivileged`, raises BPF memory limits, checks privileges, starts a root JSON object when needed, then runs sections in order. If the `bpf()` syscall probe fails, later program/map/helper probing is skipped. Program and map probes iterate libbpf's known type-name tables until a NULL name. Helper probes iterate `helper_name[]`, optionally skipping helpers that create noisy kernel logs unless `full` is selected.

## Dependencies
The file depends on libbpf probe APIs (`libbpf_probe_bpf_prog_type()`, `libbpf_probe_bpf_map_type()`, `libbpf_probe_bpf_helper()`), raw `bpf_prog_load()` and `bpf_map_create()` calls for device/offload and misc probes, `/proc/sys` settings for JIT and unprivileged status, `read_kernel_config()` from `common.c`, and globals/output declarations from `main.h`. With `USE_LIBCAP`, it also depends on libcap headers and capability APIs.

## Integration Points
`main.c` exposes this command as `feature`. `common.c` supplies `set_max_rlimit()` and kernel config parsing. JSON output uses `json_writer.c`; macro and plain modes write directly to stdout. Device probing uses `if_nametoindex()` and is intentionally limited to offload-relevant program/map types.

## Risks
Feature probes are environment-sensitive: privilege, kernel version, device firmware, procfs availability, and backports can all change results. Some probes infer support from verifier error text, especially helper probing for offloaded programs. Macro output only dumps selected kernel config options when `macro_dump` is set. Running unprivileged probing without libcap is unsupported.

## Test/Build Signals
Build signals include libbpf type-name/probe symbols and optional `USE_LIBCAP`. Runtime signals include `bpftool feature probe kernel`, `bpftool -j feature probe`, `bpftool feature probe dev <ifname>`, `bpftool feature probe macros prefix FOO_`, and `bpftool feature list_builtins helpers`. Important failure signals are missing privileges, absent procfs, unavailable kernel config files, and unsupported device offload probes.
