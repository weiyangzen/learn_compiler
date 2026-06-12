# Research: sources/icecream/client/Makefile.am

## Purpose

This Automake fragment defines how the Icecream client executable and client-side static library are built and installed. It is the build-level integration point for the client sources in this subset.

## Important APIs/data structures

The key variables are `bin_PROGRAMS = icecc`, `bin_SCRIPTS`, `noinst_LIBRARIES = libclient.a`, `libclient_a_SOURCES`, `icecc_SOURCES`, `icecc_LDADD`, `noinst_HEADERS`, `AM_CPPFLAGS`, `install-exec-local`, and `uninstall-local`.

## Control flow

Automake builds `libclient.a` from client implementation files, links `icecc` against that library and `../services/libicecc.la`, installs helper scripts, and then creates wrapper symlinks such as `icerun`, `gcc`, `g++`, and optional Clang aliases into `$(pkglibexecdir)/bin`.

## Dependencies

It depends on Automake, sibling client sources not all listed in this work item (`local.cpp`, `remote.cpp`, `util.cpp`, `md5.c`, `safeguard.cpp`, `main.cpp`), and the services library from `../services`.

## Integration points

This file is what pulls `arg.cpp`, `argv.c`, `argv.h`, `client.h`, and `cpp.cpp` into the build, and it exposes the final `icecc` binary shape to the rest of the project.

## Risks

Symlink installation logic is platform-sensitive and assumes wrapper names are safe to overwrite. Source membership in `libclient.a` is also the contract that keeps cross-file declarations in `client.h` meaningful.

## Test/build signals

The main signals are successful build and link of `icecc`, plus correct install and uninstall of the wrapper symlinks.
