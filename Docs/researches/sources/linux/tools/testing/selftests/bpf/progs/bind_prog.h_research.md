# Research: sources/linux/tools/testing/selftests/bpf/progs/bind_prog.h

## Purpose
Implements cgroup bind selftest programs for IPv4/IPv6 sockets. It rewrites or denies bind attempts and checks bind-related socket options so the harness can verify cgroup/bind hook behavior.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: none declared in this file.

## Control Flow
The cgroup bind entrypoint inspects the requested sockaddr, optionally updates address/port fields, then calls helper routines that set or validate `SO_BINDTODEVICE`, `SO_REUSEPORT`, and related options. Deny variants return failure to test enforcement paths.

## Dependencies
Includes: none declared in this file. Defined macros: `__BIND_PROG_H__`, `load_byte`, `load_word`. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Loaded by cgroup socket bind tests and attached to a test cgroup. User-space opens sockets, performs bind calls, and checks rewritten sockaddrs, denied binds, and socket-option side effects.

## Risks
main risk is silent behavioral drift if globals, section names, or expected return values stop matching the user-space harness

## Test/Build Signals
socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
