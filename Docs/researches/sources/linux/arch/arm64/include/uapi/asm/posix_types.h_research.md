# Research: sources/linux/arch/arm64/include/uapi/asm/posix_types.h

## Purpose
- Supplies ARM64 legacy POSIX type aliases before including the generic POSIX type set.

## Important APIs/data structures
- `__kernel_old_uid_t` and `__kernel_old_gid_t` are defined as `unsigned short`, then the header forwards to `asm-generic/posix_types.h`.

## Control flow
- Compile-time only; it seeds compatibility typedefs used by older ABIs and then inherits the rest of the generic definitions.

## Dependencies
- Depends on the generic POSIX type header.

## Integration points
- Part of the UAPI type contract used by libc headers and compatibility structures.

## Risks
- Legacy width mismatches would mainly affect compat or old-ABI users rather than new native code, which makes regressions easy to miss.

## Test/build signals
- Headers-install and userspace structure compatibility checks are the useful signals.
