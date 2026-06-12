# Research: sources/linux/tools/testing/selftests/mm/Makefile

## Purpose
This Makefile orchestrates the large mm selftest suite: compiling many generated binaries, registering wrapper scripts, detecting local optional dependencies, and adding architecture-specific targets.

## Important APIs/Data Structures
It defines `LOCAL_HDRS`, includes `local_config.mk`, derives `ARCH`, disables built-in make rules, sets common `CFLAGS`/`LDLIBS`, declares extensive `TEST_GEN_FILES`, `TEST_PROGS`, and `TEST_FILES`, and creates `local_config.mk`/`.h` via `check_config.sh`. It also configures x86 32/64-bit protection-key variants and optional module directory `page_frag`.

## Control Flow
After architecture detection, it builds a broad list of mm binaries, conditionally adds targets based on architecture and compiler capability, includes `../lib.mk`, adds helper dependencies (`vm_util.c`, `thp_settings.c`, `uffd-common.c`, `pkey_util.c`), and emits warnings for missing 32-bit support, liburing, or page_frag prerequisites.

## Dependencies
It depends on kernel headers, top-level source paths, compiler feature checks, liburing detection, libcap/libnuma for selected binaries, pthread/rt/math libraries, and optional kernel build artifacts such as `Module.symvers`.

## Integration Points
This is the central build integration point for the mm selftest directory. The listed files in this work item are only a subset of the binaries/scripts registered here.

## Risks
The Makefile is sensitive to architecture, cross-compile prefixes, optional libraries, and generated local config files. If new categories omit wrapper scripts, comments warn that CI may not run them.

## Test/Build Signals
Successful `make` creates many binaries and generated config files. Warnings for missing liburing/page_frag/32-bit support indicate reduced coverage rather than total failure. Specific target failures usually point to missing headers or libraries.
