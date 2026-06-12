# Research: sources/llvm-project/libc/cmake/modules/system_features/check_sys_random.cpp

**Purpose:** Compile-time system header probe for `<sys/random.h>` availability.

**Important APIs/Data Structures:** The file exposes no functions; the important API is the platform header `<sys/random.h>` itself.

**Control Flow:** There is no runtime path. The CMake check compiles a translation unit containing only the include; success means the header can be found and parsed with the active compiler and sysroot.

**Dependencies:** Depends on the target system include paths and libc/kernel header availability.

**Integration Points:** The result can gate libc code paths or tests that use `getrandom`-related system declarations.

**Risks:** Header presence does not prove that every expected symbol is linkable or usable on the runtime system. Cross-compiling can also find headers from a sysroot that differs from deployment.

**Test/Build Signals:** The build signal is a successful CMake compile check for this file. Failures should disable system-random-dependent code rather than allowing later include errors.
