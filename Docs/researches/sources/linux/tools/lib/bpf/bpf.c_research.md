# Research: sources/linux/tools/lib/bpf/bpf.c

## Purpose
This file implements libbpf's low-level wrappers around the Linux `bpf()` syscall. It translates typed libbpf APIs and option structs into `union bpf_attr`, handles compatibility retries, fd hygiene, memlock setup, and normalized error returns.

## Important APIs/Data Structures
- Internal syscall helpers: `ptr_to_u64()`, `sys_bpf()`, `sys_bpf_fd()`, and `sys_bpf_prog_load()`.
- Resource helpers: `probe_memcg_account()`, `libbpf_set_memlock_rlim()`, and `bump_rlimit_memlock()`.
- Map APIs: create, update, lookup, lookup/delete, delete, next key, freeze, and batch operations.
- Program/BTF APIs: `bpf_prog_load()`, `bpf_btf_load()`, test run, bind map, stream read, and struct_ops association.
- Object/link/query APIs: pin/get, attach/detach, link create/update/detach, iter create, id iteration, fd-by-id, info-by-fd, raw tracepoint open, task fd query, stats enable, and token create.
- Uses libbpf option macros such as `OPTS_VALID`, `OPTS_GET`, `OPTS_SET`, and `OPTS_ZEROED`.

## Control Flow
1. Public functions validate option struct sizes and mutually exclusive fields.
2. They zero a `union bpf_attr` up to the command-relevant field with `offsetofend()`.
3. Pointer arguments are cast to `__u64`; scalar options are copied into the right attr union member.
4. Syscall wrappers invoke `bpf()` with the command and return libbpf-normalized results, preserving `errno` semantics through `libbpf_err_errno()`.
5. Program and BTF load paths optionally bump memlock, retry on `EAGAIN`, retry with adjusted func/line info records on `E2BIG`, and retry with verifier logs when requested.
6. Link creation selects attach-type-specific attr substructures and falls back to raw tracepoint open for selected older-kernel cases.

## Dependencies
- Linux UAPI headers `<linux/bpf.h>` and `<linux/filter.h>` plus architecture syscall numbers for `__NR_bpf` fallback.
- libbpf internal support from `libbpf.h` and `libbpf_internal.h` for error handling, feature probes, option macros, string copy, and fd sanitization.
- `setrlimit(RLIMIT_MEMLOCK)` for older memory accounting behavior.

## Integration Points
- This is the core low-level syscall layer underneath higher-level libbpf object loading APIs.
- Public declarations live in `bpf.h`; ABI export/versioning is controlled by libbpf build files and map file.
- Integrates with kernel feature probing to avoid using unsupported names, memlock behavior, or link-create features.

## Risks
- API correctness depends on exact `union bpf_attr` field sizes and `offsetofend()` boundaries matching the running kernel's expectations.
- Many APIs pass caller-owned pointers directly to the kernel; callers must ensure lifetime, alignment, and buffer sizes.
- Global memlock state (`memlock_bumped`, `memlock_rlim`) is process-wide and not synchronized.
- Compatibility retry logic is subtle and can mask the first error path; verifier logs and line info adjustment should be regression-tested carefully.
- Some newer options are accepted only when the option tail is zeroed; callers with uninitialized option structs can get `-EINVAL`.

## Test/Build Signals
- Build requires the current tools UAPI headers, libbpf internals, and architecture support for `__NR_bpf`.
- Runtime tests need kernels with relevant BPF features and should cover old/new kernel fallbacks, option validation, error normalization, log retry, memlock behavior, fd-by-id tokens, and link attach variants.
- The libbpf makefile's ABI check should catch newly exported symbols missing from version scripts.
