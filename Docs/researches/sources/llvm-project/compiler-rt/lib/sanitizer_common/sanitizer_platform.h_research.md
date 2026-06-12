# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform.h

## Purpose
`sanitizer_platform.h` is the central platform and architecture feature map for compiler-rt sanitizer common code. It converts compiler predefined macros into stable `SANITIZER_*` macros used by the rest of the sanitizer runtime to choose OS support, architecture support, allocator strategy, virtual address limits, libc variants, symbolizer behavior, and platform workarounds.

## Important APIs/data structures
This file exposes preprocessor APIs rather than C++ functions or structs. The important macro groups are OS and libc selectors such as `SANITIZER_LINUX`, `SANITIZER_FREEBSD`, `SANITIZER_NETBSD`, `SANITIZER_APPLE`, `SANITIZER_WINDOWS`, `SANITIZER_ANDROID`, `SANITIZER_FUCHSIA`, `SANITIZER_GLIBC`, `SANITIZER_MUSL`, `SANITIZER_POSIX`, and Apple subplatform macros for macOS, iOS, simulators, watchOS, tvOS, and DriverKit.

The architecture and ABI selectors include `SANITIZER_WORDSIZE`, `FIRST_32_SECOND_64`, `SANITIZER_X32`, `SANITIZER_X64`, `SANITIZER_I386`, `SANITIZER_MIPS*`, `SANITIZER_S390*`, `SANITIZER_SPARC*`, `SANITIZER_PPC*`, `SANITIZER_ARM`, `SANITIZER_ARM64`, `SANITIZER_RISCV64`, `SANITIZER_LOONGARCH64`, `SANITIZER_AMDGPU`, `SANITIZER_NVPTX`, and `SANITIZER_SPIRV`.

The policy macros include `SANITIZER_CAN_USE_ALLOCATOR64`, `SANITIZER_MMAP_BEGIN`, `SANITIZER_MMAP_RANGE_SIZE`, `SANITIZER_SIGN_EXTENDED_ADDRESSES`, `SANITIZER_USES_UID16_SYSCALLS`, `SANITIZER_POINTER_FORMAT_LENGTH`, `MSC_PREREQ`, `SANITIZER_NON_UNIQUE_TYPEINFO`, `SANITIZER_NLDBL_VERSION`, `SANITIZER_SUPPRESS_LEAK_ON_PTHREAD_EXIT`, `SANITIZER_MADVISE_DONTNEED`, `SANITIZER_CACHE_LINE_SIZE`, `SANITIZER_SYMBOLIZER_MARKUP`, `SANITIZER_SUPPORTS_INIT_FOR_DLOPEN`, `SANITIZER_SUPPORTS_THREADLOCAL`, `SANITIZER_START_BACKGROUND_THREAD_IN_ASAN_INTERNAL`, `SANITIZER_TERMIOS_IOCTL_CONSTANTS`, and `STRIP_MTE_TAG`.

## Control flow
All behavior is compile-time preprocessor control flow. The file first rejects unsupported operating systems with `#error`. It conditionally includes `<features.h>`, excluding Android, so glibc detection is available without breaking assembly-oriented contexts. It then builds OS macros, derives aggregate concepts such as POSIX and musl, selects word size, and branches through architecture-specific blocks.

Later sections derive runtime policy from those platform macros. Examples include disabling `SizeClassAllocator64` on selected platforms, choosing VMA ranges by architecture, marking SPARC64 sign-extended addresses, selecting `MADV_FREE` versus `MADV_DONTNEED`, and disabling termios ioctl constants for newer glibc. The final `STRIP_MTE_TAG` macro masks Apple 64-bit memory-tag bits and is otherwise identity.

## Dependencies
The file depends primarily on compiler predefined macros and optional system headers. `<features.h>` is included only when available and not Android. Apple builds include `<TargetConditionals.h>`. Several decisions depend on ABI macros such as `_WIN64`, `_LP64`, `_M_X64`, `_M_ARM64`, `_CALL_ELF`, `_MIPS_SIM`, `__riscv_xlen`, and `__GLIBC_PREREQ`.

## Integration points
Nearly every sanitizer common header and source file can include this file to decide whether code should compile on a target. In this work item, `sanitizer_platform_interceptors.h` builds its `SI_*` and `SANITIZER_INTERCEPT_*` map from these macros, and the platform-limits `.cpp` files use `SANITIZER_FREEBSD`, `SANITIZER_LINUX`, and `SANITIZER_NETBSD` to compile only on matching targets.

Allocator code, mmap address mapping, symbolization, leak suppression, libc interceptor selection, and low-level syscall compatibility all rely on these macros having precise values. Incorrect values here propagate widely because this file is the platform contract for sanitizer common code.

## Risks
The biggest risk is compile-time misclassification. A wrong OS, libc, architecture, ABI, or VMA macro can enable code that does not compile or, worse, compiles with incorrect runtime assumptions. Several branches encode narrow platform knowledge, including PowerPC ABI variants, RISC-V VMA size, glibc long-double symbol versions, and glibc 2.41 termios changes. These need maintenance when toolchains, libc headers, or target ABIs change.

Another risk is dependency sensitivity. Including `<features.h>` and Apple target headers is necessary for detection, but the file must remain usable in unusual compiler-rt build contexts. The Android exclusion around `<features.h>` documents one such fragility.

## Test/build signals
The strongest signal is a successful compiler-rt sanitizer build across supported OS and architecture matrices. Compile-time failures can come from the explicit unsupported-OS `#error`, missing platform headers, unavailable predefined macros, or inconsistent macro combinations. Downstream runtime and interceptor tests indirectly validate policy choices such as allocator selection, mmap range assumptions, `MADV_*` behavior, termios constant availability, and thread-local support.
