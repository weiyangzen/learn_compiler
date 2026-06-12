# Research: sources/linux/include/uapi/asm-generic/Kbuild

## Purpose
This Kbuild fragment declares the mandatory generic asm UAPI headers that architectures should provide or inherit. It is part of the exported-header build system rather than a C header.

## Important APIs/Data Structures
The meaningful data is Kbuild variable assignment and condition handling. Detected assignments include ``mandatory-y += auxvec.h``, ``mandatory-y += bitsperlong.h``, ``mandatory-y += bpf_perf_event.h``, ``mandatory-y += byteorder.h``, ``mandatory-y += errno.h``, ``mandatory-y += fcntl.h``, ``mandatory-y += ioctl.h``, ``mandatory-y += ioctls.h``, ``mandatory-y += ipcbuf.h``, ``mandatory-y += mman.h``, ``mandatory-y += msgbuf.h``, ``mandatory-y += param.h``, ``mandatory-y += poll.h``, ``mandatory-y += posix_types.h``, ``mandatory-y += ptrace.h``, ``mandatory-y += resource.h``, ``mandatory-y += sembuf.h``, ``mandatory-y += setup.h``, ``mandatory-y += shmbuf.h``, ``mandatory-y += sigcontext.h``, plus 11 more. The file has 36 source lines and no C structs or trace macros.

## Control Flow
Control flow is makefile evaluation. `ifeq` blocks and wildcard checks select whether exported headers should be suppressed or marked mandatory. The result feeds the header-install target rather than kernel runtime behavior.

## Dependencies
The file depends on Kbuild variables such as `srctree`, `objtree`, and `SRCARCH`, plus the presence or absence of architecture-specific UAPI headers. It has no C preprocessor include dependencies.

## Integration Points
Integration is through `usr/include/asm` header installation for architectures using asm-generic fallbacks. Downstream libc builds, SDKs, and user programs indirectly consume the installed result.

## Risks
Incorrect mandatory or no-export decisions can install unusable generic headers, omit required ABI headers, or expose headers for architectures that do not support them. These are packaging and ABI-surface risks rather than runtime kernel risks.

## Test/Build Signals
Useful signals are successful `make headers_install`, inspection of the generated `usr/include` tree for the relevant architecture, and build tests for simple user-space programs including the exported headers controlled by `Kbuild`.
