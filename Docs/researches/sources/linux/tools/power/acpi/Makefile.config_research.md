# Research: sources/linux/tools/power/acpi/Makefile.config

## Purpose

`Makefile.config` defines shared build configuration for the ACPI userspace tools, including source/output roots, installation paths, compiler flags, and debug/strip behavior.

## Important APIs and Data Structures

Important variables include `srctree`, `OUTPUT`, `DEBUG`, `V`, `DESTDIR`, `bindir`, `sbindir`, `mandir`, `CROSS_COMPILE`, `CFLAGS`, `KERNEL_INCLUDE`, `ACPICA_INCLUDE`, `QUIET`, `ECHO`, and `STRIPCMD`. The `cc-supports` make function probes compiler flags.

## Control Flow

The file derives `srctree` if absent, imports the common tools make include, rewrites `OUTPUT` when `O=` is supplied, appends ACPICA and copied kernel include paths, then selects either debug flags or optimized/stripped production flags.

## Dependencies

It depends on the repository layout around `../../scripts/Makefile.include`, `../../../drivers/acpi/acpica`, and generated/copied kernel ACPI headers.

## Integration Points

Tool-specific Makefiles include this file before `Makefile.rules` so they all share installation and compiler policy.

## Risks

Path derivation is layout-sensitive, and the default `DEBUG=true` intentionally disables stripping and strong optimization. Cross builds depend on callers setting `CC` and related variables consistently.

## Test and Build Signals

Signals include successful native and `O=` builds, expected `-D_LINUX` include resolution, quiet/verbose output toggling via `V=`, and different strip behavior for `DEBUG=true` versus `false`.
