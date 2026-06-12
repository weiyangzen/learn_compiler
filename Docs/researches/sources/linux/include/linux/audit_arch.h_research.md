# Research: sources/linux/include/linux/audit_arch.h

## Purpose

`audit_arch.h` declares architecture-layer support for syscall audit classification. It separates native and compat syscall classes and exposes compatibility syscall class tables used by audit rule matching.

## Important APIs and Data Structures

The main data structure is `enum auditsc_class_t`, with classes for native syscalls, compat syscalls, open/openat/openat2, socketcall, execve, and `AUDITSC_NVALS` as the count. The main function declaration is `audit_classify_compat_syscall(int abi, unsigned syscall)`.

The header also declares compat syscall class arrays: `compat_write_class`, `compat_read_class`, `compat_dir_class`, `compat_chattr_class`, and `compat_signal_class`.

## Control Flow

There is no executable control flow in this header. It provides enum values and extern declarations consumed by audit classification code. Runtime classification is performed by the implementation behind `audit_classify_compat_syscall()` and by code that indexes or registers the declared syscall class arrays.

## Dependencies

The header has no direct includes beyond its include guard. It depends on the audit subsystem and architecture audit implementations to define the extern function and class arrays when compat syscall auditing is supported.

It is included by `audit.h`, making these architecture classification declarations available to the core audit API.

## Integration Points

This file integrates architecture-specific syscall tables with generic audit rule handling. Compat syscall classes let audit distinguish 32-bit compatibility syscalls from native syscalls and apply correct rule classes for file, directory, chmod/chown attribute, signal, socket, exec, and open-related operations.

## Risks

The primary risk is classification drift. If compat syscall tables are incomplete or use the wrong ABI, audit rules may miss events or match the wrong syscall class. Enum value changes must stay synchronized with any arrays indexed by `AUDITSC_NVALS` or class IDs.

## Test and Build Signals

Build signals include successful audit builds on architectures with and without compat syscall support. Runtime signals include audit rules matching expected compat open, socket, exec, write, read, directory, attribute-change, and signal syscalls. No build or test was run for this report.
