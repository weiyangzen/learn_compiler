# Research: sources/linux/tools/testing/selftests/bpf/progs/file_reader.c

## Purpose
Kernel-object and iterator selftest that reads file, VMA, IMA, or DMA-BUF state through tracing/iterator helpers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map arrmap (BPF_MAP_TYPE_ARRAY)`
- `program SEC (license)`
- `program SEC (.maps)`
- `program on_open_expect_fault (lsm/file_open)`
- `program on_open_validate_file_read (lsm/file_open)`
- `global char user_buf[256000]`
- `global char tmp_buf[256000]`
- `global int pid = 0`
- `global int err, run_success = 0`
- `helper bpf_dynptr_adjust`
- `helper bpf_dynptr_file_discard`
- `helper bpf_dynptr_from_file`
- `helper bpf_dynptr_read`
- `helper bpf_for`
- `helper bpf_get_current_pid_tgid`
- `helper bpf_get_current_task_btf`
- `helper bpf_get_task_exe_file`
- `helper bpf_map_lookup_elem`
- `helper bpf_put_file`
- `helper bpf_task_work_schedule_signal`
Type declarations visible in this file include `struct elem`.

## Control Flow
- `SEC` attaches at `license` and implements the section-specific assertion with direct C logic.
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `on_open_expect_fault` attaches at `lsm/file_open` and filters or records the current test process; records status in global `err`; calls `bpf_dynptr_file_discard`, `bpf_dynptr_from_file`, `bpf_dynptr_read`, `bpf_get_current_pid_tgid`, `bpf_get_current_task_btf`, and 2 more; has zero-return paths used for filtering, denial, or success depending on attach type.
- `on_open_validate_file_read` attaches at `lsm/file_open` and filters or records the current test process; records status in global `err`; calls `bpf_get_current_pid_tgid`, `bpf_get_current_task_btf`, `bpf_map_lookup_elem`, `bpf_task_work_schedule_signal`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"errno.h"`.
- BPF helper/kfunc calls used in the source include `bpf_dynptr_adjust`, `bpf_dynptr_file_discard`, `bpf_dynptr_from_file`, `bpf_dynptr_read`, `bpf_for`, `bpf_get_current_pid_tgid`, `bpf_get_current_task_btf`, `bpf_get_task_exe_file`, `bpf_map_lookup_elem`, `bpf_put_file`, `bpf_task_work_schedule_signal`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `lsm/file_open`, `lsm/file_open`.
- Maps provide the user-space synchronization surface: `arrmap (BPF_MAP_TYPE_ARRAY)`.
- Top-level globals such as `char user_buf[256000]`, `char tmp_buf[256000]`, `int pid`, `int err, run_success` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"errno.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
