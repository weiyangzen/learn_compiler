# Research: sources/linux/samples/Kconfig

## Purpose
Defines the kernel configuration menu for optional sample code, including user-space samples, loadable sample modules, Rust samples, DAMON samples, and feature-specific demonstration programs.

## Important APIs/Data Structures
The main symbol is `SAMPLES`. It defines many `SAMPLE_*` configs, plus capability symbols `HAVE_SAMPLE_FTRACE_DIRECT` and `HAVE_SAMPLE_FTRACE_DIRECT_MULTI`. Dependencies use `depends on`, `select`, `default`, and nested `source` statements.

## Control Flow
When `SAMPLES` is enabled, individual sample options become visible and can select directories in `samples/Makefile`. Some samples require module builds (`&& m`), installed headers, link-capable compilers, or kernel subsystems such as tracing, VFIO, livepatch, cgroups, and TSM.

## Dependencies
Depends on Kconfig symbols throughout the kernel: `EVENT_TRACING`, `KPROBES`, `CONFIGFS_FS`, `CC_CAN_LINK`, `HEADERS_INSTALL`, `VFIO`, `LIVEPATCH`, `CGROUPS`, and others. It also sources `samples/rust/Kconfig` and `samples/damon/Kconfig`.

## Integration Points
The generated config symbols drive `samples/Makefile`, subdirectory builds, and sample module/user-program inclusion. It is the user-facing entry point under kernel configuration.

## Risks
Incorrect dependencies can expose samples that fail to build or hide valid samples. `select` can force subsystem symbols unexpectedly. User-space samples need headers and toolchain support, so missing `HEADERS_INSTALL` or `CC_CAN_LINK` guards are common failure modes.

## Test/Build Signals
Signals include `make menuconfig` visibility, `make samples/`, allmodconfig coverage, and targeted builds with representative `SAMPLE_*` options enabled as modules and built-ins where allowed.
