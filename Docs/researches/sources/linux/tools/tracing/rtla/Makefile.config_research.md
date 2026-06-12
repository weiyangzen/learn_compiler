# Research: sources/linux/tools/tracing/rtla/Makefile.config

## Purpose
This configuration fragment probes RTLA build dependencies, enforces required libtrace versions, enables optional features, and determines whether BPF skeleton support is compiled in.

## Important APIs/Data Structures
Important variables are `LIBTRACEEVENT_MIN_VERSION`, `LIBTRACEFS_MIN_VERSION`, `STOP_ERROR`, `BUILD_BPF_SKEL`, `CFLAGS`, `EXTLIBS`, `feature-*` results, and the `lib_setup` macro. It defines build-time macros such as `HAVE_LIBCPUPOWER_SUPPORT` and `HAVE_BPF_SKEL`.

## Control Flow
The file requires pkg-config for trace libraries, feature-checks `libtraceevent` and `libtracefs`, verifies minimum versions, and errors if either required dependency is missing or too old. It then probes optional `libcpupower` and `libcheck`. BPF skeletons default on, but missing libbpf, clang BPF CO-RE, or bpftool skeleton support disables them and omits `HAVE_BPF_SKEL`.

## Dependencies
It depends on `tools/scripts/utilities.mak`, feature-check infrastructure from the including Makefile, pkg-config, and package names for libtraceevent, libtracefs, libcpupower, libcheck, and libbpf. BPF skeleton support also depends on clang and bpftool capabilities.

## Integration Points
`sources/linux/tools/tracing/rtla/Makefile` includes this file before compiling. Its output controls conditional code in RTLA sources, especially `timerlat_bpf.h` and `timerlat_bpf.c`, and controls whether example/test BPF objects are compiled.

## Risks
Missing optional dependencies silently reduce feature coverage: no cpupower means no deepest-idle-state control, no check means no unit-test support, and no BPF stack means tracefs fallback. Minimum trace library versions are hard failures. Cross-compilation can be misdetected if pkg-config points at host libraries.

## Test/Build Signals
Expected success records detected configs for required libraries and possibly optional ones. Expected failures include explicit messages for too-old libtraceevent/libtracefs or missing required libraries, ending with `Please, check the errors above.`
