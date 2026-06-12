# Research: sources/gcc/libgo/sysinfo.c

## Purpose
This file is not normal runtime code; it is input to the `mksysinfo.sh` generation pipeline. GCC compiles it with `-fdump-go-spec` so libgo can derive Go-visible constants, type layouts, and system ABI details from the host/target C environment.

## Important APIs/data structures
- A huge include set covering networking, signals, ptrace, epoll, mounts, timing, BPF, TUN/TAP, sysinfo, RT netlink, FFI, and more.
- Enum materialization of otherwise expression-only constants such as `TIOCGWINSZ_val`, `TUNSETIFF_val`, `BIOC*`, `SO_RCVTIMEO_val`, `SIOCGIFMTU_val`, and `epoll_data_offset`.
- Typedef shims `libgo_loff_t_type` and `libgo_off_t_type`.
- Clang-only DWARF retention macros `TREF`, `OTREF`, `SREF`, `EREF` plus many concrete type/constant references.

## Control flow
There is effectively no runtime behavior. The file’s “flow” is compile-time: include every relevant system header that may define Go-facing ABI, normalize troublesome constants into plain enum literals, and, when compiling with clang, create explicit references so DWARF-based fallback tooling cannot discard needed types or constants.

## Dependencies
- `config.h` feature probes for every conditional include.
- Host/target libc, kernel headers, and optional libffi headers.
- The external `mksysinfo.sh` / `-fdump-go-spec` toolchain pipeline.

## Integration points
- Feeds generated artifacts such as `runtime.inc` and other Go syscall/runtime metadata.
- Bridges system header reality into libgo’s generated Go bindings for networking, filesystems, signals, process control, and device interfaces.

## Risks
- Highly sensitive to system-header variation across OS/libc versions.
- The include matrix intentionally works around known clashes (for example Linux ptrace header conflicts and SGI quirks), so future header changes can easily break generation.
- Missing a needed type/constant reference can silently degrade generated bindings, especially in the clang/DWARF fallback path.

## Test/build signals
- This file is itself a build-generation signal: comments explicitly state it is compiled with `-fdump-go-spec`.
- Extensive `HAVE_*` guards show configure-driven portability coverage.
- Success is primarily measured by generated metadata correctness and downstream libgo build health, not by direct execution tests.
