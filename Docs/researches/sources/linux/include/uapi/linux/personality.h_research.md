# Research: sources/linux/include/uapi/linux/personality.h

## Purpose
This header defines process personality flags and low-byte personality types used by the Linux `personality(2)` ABI for compatibility behavior and address-space policy.

## Important APIs/Data Structures
Flags include `UNAME26`, `ADDR_NO_RANDOMIZE`, `FDPIC_FUNCPTRS`, `MMAP_PAGE_ZERO`, `ADDR_COMPAT_LAYOUT`, `READ_IMPLIES_EXEC`, address limit flags, inode/time compatibility flags, and `STICKY_TIMEOUTS`. `PER_CLEAR_ON_SETID` lists security-sensitive flags cleared on setuid/setgid exec. Personality constants include Linux variants and legacy UNIX personalities such as SVR4, BSD, SunOS, IRIX, Solaris, OSF, and HPUX. `PER_MASK` selects the low personality byte.

## Control Flow
Userspace passes a personality value to `personality(2)`, combining a low-byte personality type with high compatibility flags. The kernel applies process execution and memory-layout behavior according to those bits and clears sensitive flags across privileged exec according to `PER_CLEAR_ON_SETID`.

## Dependencies
The header has no explicit type dependencies.

## Integration Points
It integrates with compatibility loaders, emulation layers, executable format handlers, hardening tools, and process launchers that need to disable ASLR or emulate legacy behavior.

## Risks
Some flags directly affect security posture, especially `ADDR_NO_RANDOMIZE`, `READ_IMPLIES_EXEC`, `ADDR_COMPAT_LAYOUT`, and `MMAP_PAGE_ZERO`. The low byte avoids the top bit due to conflict with error returns, so new personality type values must stay within the defined mask convention.

## Test/Build Signals
Build checks verify constants. Runtime tests can call `personality(2)` to set and read back values, then validate ASLR, executable mapping behavior, timeout semantics, or setuid clearing behavior in controlled test programs.
