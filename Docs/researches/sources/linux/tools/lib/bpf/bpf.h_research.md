# Research: sources/linux/tools/lib/bpf/bpf.h

## Purpose
This public header declares libbpf's low-level BPF syscall wrapper API and the forward/backward-compatible option structs used by those wrappers.

## Important APIs/Data Structures
- Public option structs include `bpf_map_create_opts`, `bpf_prog_load_opts`, `bpf_btf_load_opts`, batch/map pin/get options, attach/detach/link options, query options, test-run options, fd-by-id options, token options, stream-read options, and struct_ops association options.
- Each extensible option struct starts with `size_t sz` and has a `__last_field` macro for libbpf option validation.
- Public APIs cover map operations, program load/attach/detach/query/test, object pin/get/info, link create/update/detach, id/fd lookup, raw tracepoints, task fd query, stats, token creation, stream read, and struct_ops association.
- C++ compatibility wraps declarations in `extern "C"` and adapts `bpf_enable_stats()` enum handling.

## Control Flow
- Header only declares contracts; implementation lives in `bpf.c`.
- Option struct design lets callers pass shorter older structs while newer libbpf validates that unknown tail bytes are zero.

## Dependencies
- Includes `<linux/bpf.h>`, standard bool/size/int headers, `libbpf_common.h`, and `libbpf_legacy.h`.
- Callers must link against libbpf and run on kernels supporting requested BPF commands.

## Integration Points
- Installed by the libbpf makefile as `include/bpf/bpf.h`.
- Forms the ABI surface consumed by perf, selftests, and external applications that prefer syscall-level control over higher-level object APIs.
- Option structs map almost one-to-one to fields in `union bpf_attr`.

## Risks
- The API surface is large and tied closely to evolving kernel UAPI; stale headers or old kernels can reject newer fields.
- Callers must initialize option structs with libbpf macros or zero them manually; uninitialized padding/tail fields cause validation failures.
- Many buffer-size contracts are documented but not enforceable by the type system.
- Some compatibility aliases/unions, such as replace program fd naming, require care when evolving struct layout.

## Test/Build Signals
- Header ABI checks should compile C and C++ consumers.
- libbpf symbol/version checks should include all `LIBBPF_API` functions declared here.
- Runtime tests should pair every option struct with default, short-size, and invalid-tail cases.
