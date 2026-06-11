# Research: sources/llvm-project/clang/test/Driver/sycl-offload-jit-unix.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sycl-offload-jit-unix.cpp`
Purpose: checks SYCL offload JIT library discovery and automatic SYCL header include-path injection using a fake install tree on Unix. Important configs are `-fsycl`, `-no-canonical-prefixes`, and the two runtime layouts (`lib/<triple>/libLLVMSYCL.so` vs flat `lib/`); integration role is locating the SYCL runtime relative to the driver binary. Risk: path-resolution logic is fragile and platform-specific, hence the controlled symlinked setup.
