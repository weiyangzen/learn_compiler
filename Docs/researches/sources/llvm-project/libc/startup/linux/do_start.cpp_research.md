# Research: sources/llvm-project/libc/startup/linux/do_start.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/linux/do_start.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Key data structures include global `AppProperties app`, static `ThreadAttributes main_thread_attrib`, static `TLSDescriptor tls`, and callback typedefs for init/fini arrays.

## Control Flow
`do_start` obtains the main thread id, decodes argv/envp/auxv from `app.args`, initializes `environ`, records page and hardware capability data, finds program headers for base, TLS, and GNU properties, applies IRELATIVE relocations when present, initializes and installs TLS, registers fini callbacks, calls init arrays, invokes `main`, and terminates through `exit`.

## Dependencies
Includes: `startup/linux/do_start.h`, `config/linux/app.h`, `hdr/elf_proxy.h`, `hdr/link_macros.h`, `hdr/stdint_proxy.h`, `src/__support/OSUtil/linux/auxv.h`, `src/__support/OSUtil/syscall.h`, `src/__support/macros/config.h`, `src/__support/threads/thread.h`, `src/stdlib/atexit.h`, ...

## Integration Points
Called by architecture `_start` files after they populate startup arguments; depends on architecture TLS and IRELATIVE implementations plus libc atexit/exit/environ support.

## Risks
This is highly order-sensitive: errno/TLS use before TLS setup, bad auxv parsing, missing PT_TLS, relocation base mistakes, or callback ordering can prevent process startup.

## Test/Build Signals
Signals are architecture startup integration tests, successful linked executables, and smoke tests proving constructors, destructors, TLS, argv/envp, and ifuncs work.
