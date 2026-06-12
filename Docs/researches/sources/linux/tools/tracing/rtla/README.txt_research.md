# Research: sources/linux/tools/tracing/rtla/README.txt

## Purpose
This README describes RTLA as a set of Real-Time Linux Analysis tools that use kernel tracing to analyze real-time properties and root causes instead of treating the kernel as a black box.

## Important APIs/Data Structures
The document names RTLA's dependency surface rather than code APIs: libtracefs, libtraceevent, optional libcpupower for `--deepest-idle-state`, optional libcheck for unit tests, and BPF support dependencies libbpf, bpftool with skeleton support, and clang with BPF CO-RE support. It also mentions python3-docutils for man pages.

## Control Flow
The README provides a recommended development setup sequence: build/install libtraceevent, build/install libtracefs, build/install libcpupower, then build and install RTLA.

## Dependencies
It is a documentation artifact coupled to the RTLA Makefile feature checks. Its dependency list matches the build-time decisions in `Makefile.config` and documentation targets in `Makefile.rtla`.

## Integration Points
It orients developers before using the RTLA Makefiles and points readers to the RTLA man page for detailed usage. It also informs package maintainers which optional dependencies unlock extra command features.

## Risks
The README is high-level and can drift from `Makefile.config` if minimum versions or optional capabilities change. It does not mention every runtime requirement, such as root privileges and tracefs/debugfs availability.

## Test/Build Signals
The README's claims are validated indirectly by successful builds with required libraries, optional BPF-enabled builds when libbpf/clang/bpftool are present, and man-page generation when python3-docutils is available.
