# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_linux_s390.cpp

## Purpose
This file supplies Linux s390-specific overrides that cannot share the generic implementations safely: raw `mmap` calling convention, hand-written `clone`, and a kernel-version safety check for CVE-2016-2143 on 64-bit s390.

## Important APIs/data structures
- `internal_mmap`: packages arguments into `s390_mmap_params` and calls `__NR_mmap` or `__NR_mmap2` depending on word size.
- `internal_clone`: assembly implementation that prepares a minimum stack frame, stores `fn` and `arg`, performs the clone syscall, runs `fn(arg)` in the child, then exits.
- `FixedCVE_2016_2143`: parses `utsname.release` and, in one Ubuntu branch, `utsname.version`, to determine whether the running kernel includes the fix.
- `AvoidCVE_2016_2143`: initialization-time guard that reports a fatal warning and terminates unless the kernel is known-good or the environment override is set.

## Control flow
- `internal_mmap` converts the generic sanitizer interface into the ABI expected by s390 Linux. On 31-bit s390 it scales the file offset to 4096-byte units for `mmap2`.
- `internal_clone` validates inputs, enforces stack alignment, adjusts the child stack for ABI frame size, injects `fn` and `arg`, and uses inline assembly to split parent and child paths.
- On 64-bit s390 builds, sanitizer initialization can call `AvoidCVE_2016_2143`:
  - parse the kernel version,
  - match known safe upstream and distro-specific fixed versions,
  - allow explicit override through `SANITIZER_IGNORE_CVE_2016_2143`,
  - otherwise print a multi-line fatal diagnostic and `Die()`.

## Dependencies
- Internal helpers from `sanitizer_libc.h` and `sanitizer_linux.h`, especially `internal_uname`, `GetEnv`, `Report`, `Die`, and string/integer parsing helpers.
- System headers for `utsname`, `syscall`, and `errno`.
- Exact s390 and s390x syscall conventions.

## Integration points
- Overrides the generic `internal_mmap` and `internal_clone` declared in `sanitizer_linux.h`.
- The CVE guard is an s390-specific startup hook that protects ASan, MSan, TSan, DFSan, and LSan from known catastrophic kernel behavior when large virtual addresses and `fork()` interact.

## Risks
- The clone and mmap assembly paths are tightly coupled to s390 ABI details; small calling-convention mistakes would break thread creation or mapping.
- `FixedCVE_2016_2143` depends on distro version-string patterns. Unrecognized backports may be safe but still rejected unless the override is used.
- The safety policy is intentionally conservative and may block valid environments to avoid machine-wide crashes.

## Test/build signals
- Build gating is strict: the file only compiles for `SANITIZER_LINUX && SANITIZER_S390`.
- Runtime safety is encoded through explicit fatal checks rather than best-effort degradation.
- The comments explain the exact operational hazard, so successful initialization on known-fixed kernels is the key runtime signal.
