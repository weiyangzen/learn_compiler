# Research: sources/linux/tools/testing/selftests/bpf/Makefile.docs

## Purpose

`sources/linux/tools/testing/selftests/bpf/Makefile.docs` builds generated BPF selftest documentation from the docs make targets used by the main BPF selftest Makefile.

## Important APIs and Data Structures

Important build variables and targets include:
- `include ../../../scripts/Makefile.include`
- `include ../../../scripts/utilities.mak`
- `INSTALL ?= install`
- `RM ?= rm -f`
- `RMDIR ?= rmdir --ignore-fail-on-non-empty`
- `prefix ?= /usr/local`
- `mandir ?= $(prefix)/man`
- `man2dir = $(mandir)/man2`
- `man7dir = $(mandir)/man7`
- `SYSCALL_RST = bpf-syscall.rst`
- `MAN2_RST = $(SYSCALL_RST)`
- `HELPERS_RST = bpf-helpers.rst`

## Control Flow

Make evaluates included kernel selftest helper rules first, expands local program/object/documentation lists, then lets `lib.mk` or the included script makefiles provide the common compile, install, docs, and cleanup recipes.

## Dependencies

The file depends on the kernel selftest make infrastructure referenced by its `include` lines plus the local source/object names listed in its variables.

## Integration Points

It integrates with `make -C tools/testing/selftests/...` and with the top-level kselftest build by declaring generated programs, helper files, and local CFLAGS/LDLIBS.

## Risks

The risk is stale source discovery, missing generated-object dependencies, or host-tool/library assumptions that break cross-builds or partial selftest builds.

## Test and Build Signals

Build signals are successful `make` in this selftest directory, correct generated binary lists, and clean integration with `make kselftest` or targeted selftest invocations.
