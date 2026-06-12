# Research: sources/linux/tools/testing/selftests/bpf/progs/file_reader_fail.c

## Purpose
Kernel-object and iterator selftest that reads file, VMA, IMA, or DMA-BUF state through tracing/iterator helpers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program SEC (license)`
- `program __msg (lsm/file_open)`
- `program __msg (xdp)`
- `global int err`
- `global void *user_ptr`
- `helper bpf_dynptr_file_discard`
- `helper bpf_dynptr_from_file`
- `helper bpf_dynptr_from_xdp`
- `helper bpf_get_current_task_btf`
- `helper bpf_get_task_exe_file`

## Control Flow
- `SEC` attaches at `license` and records status in global `err`; calls `bpf_dynptr_from_file`, `bpf_get_current_task_btf`, `bpf_get_task_exe_file`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `lsm/file_open` and records status in global `err`; calls `bpf_dynptr_from_file`, `bpf_get_current_task_btf`, `bpf_get_task_exe_file`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `xdp` and calls `bpf_dynptr_file_discard`, `bpf_dynptr_from_xdp`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- BPF helper/kfunc calls used in the source include `bpf_dynptr_file_discard`, `bpf_dynptr_from_file`, `bpf_dynptr_from_xdp`, `bpf_get_current_task_btf`, `bpf_get_task_exe_file`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `lsm/file_open`, `xdp`.
- Top-level globals such as `int err`, `void *user_ptr` are intended for skeleton-side setup or result inspection when not declared constant test data.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
