# Research: sources/llvm-project/libc/shared/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/shared/CMakeLists.txt` defines installation of shared LLVM libc RPC interface headers for GPU targets. It keeps the freestanding RPC surface available under the compiler include tree when the target OS is GPU.

## Important APIs/Data Structures
Important CMake data is `LLVM_LIBC_SHARED_RPC_EXPORT_HEADERS`, containing the RPC headers listed in this file. Build/install APIs used include none declared locally, with 1 install command(s).

## Control Flow
Control flow sets the export-header list, then enters an `if(LIBC_TARGET_OS_IS_GPU)` block. For each header path, it installs the file to `${CMAKE_INSTALL_INCLUDEDIR}/shared` as part of the `libc-headers` component.

## Dependencies
Dependencies are the listed local RPC headers, `LIBC_TARGET_OS_IS_GPU`, `CMAKE_INSTALL_INCLUDEDIR`, and the `libc-headers` install component.

## Integration Points
This file connects the shared RPC headers to GPU libc installations so offloading runtimes and compiler-side users can include the same freestanding RPC interface.

## Risks
Risks include missing an RPC header from the export list, installing headers for the wrong target class, or changing the destination path without updating consumers.

## Test/Build Signals
Build signals are GPU CMake configurations installing every listed header. Test signals include install-tree include checks for `shared/rpc*.h` and non-GPU configurations avoiding these extra installs.
