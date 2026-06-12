# Research: sources/linux/scripts/ver_linux

## Purpose

`ver_linux` is an AWK diagnostic script that prints versions of host tools and loaded kernel modules relevant to building or maintaining Linux. It helps compare the current host against documented minimum tool requirements.

## Important APIs and Data Structures

- `BEGIN` contains the whole reporting sequence and calls `printversion()` for each tool.
- `version(cmd)` runs a command with stderr redirected, scans output for a version-like numeric regex, closes the command pipe, and returns the first match.
- `printversion(name, value)` prints aligned non-empty version results.
- Regex variables include `vernum`, `libc`, and `libcpp`, used for generic version detection and library discovery.
- `seen[]` deduplicates libc/libstdc++ paths discovered from `ldconfig -p`; `mods` accumulates sorted `/proc/modules` module names.

## Control Flow

The script prints a usage hint, runs `uname -a`, then probes many tools such as bash, binutils, bison, clang, gcc, make, openssl, rustc, sphinx, and filesystem utilities. Library versions are discovered by reading `ldconfig -p`, matching libc/C++ library filenames, and resolving them through `readlink`. At the end it reads `sort /proc/modules` and prints a single "Modules Loaded" line.

## Dependencies

It depends on AWK command execution, common host tools being discoverable in `PATH`, `ldconfig`, `readlink`, `/proc/modules`, and each probed command's version output containing a recognizable numeric substring. It references `Documentation/process/changes.rst` as the authoritative requirement list but does not parse it.

## Integration Points

This is a developer/support script rather than part of the kernel build graph. It is invoked manually to summarize host environment versions before troubleshooting build or runtime issues.

## Risks

Version extraction is intentionally broad and may pick the first numeric substring rather than the semantically correct version. Missing tools are silently omitted because empty version strings are not printed. Command names vary across distributions, so aliases like `grub2-install` versus `grub-install` are probed separately. Reading `/proc/modules` assumes a Linux host with procfs.

## Test and Build Signals

The primary signal is successful script execution with plausible version rows. Empty or unusual fields indicate either missing tools or version output the regex cannot parse. It is not a build dependency, but its output is a support signal for validating the host against kernel build prerequisites.
