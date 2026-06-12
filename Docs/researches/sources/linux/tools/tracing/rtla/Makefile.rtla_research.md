# Research: sources/linux/tools/tracing/rtla/Makefile.rtla

## Purpose
This Makefile fragment supplies RTLA-specific compiler defaults, install rules, tag generation, documentation targets, and release tarball creation. It is included by both the in-tree RTLA Makefile and the standalone Makefile workflow.

## Important APIs/Data Structures
It defines the `allow-override` macro and default tools `CC`, `AR`, `STRIP`, `PKG_CONFIG`, `LD_SO_CONF_PATH`, `LDCONFIG`, `RM`, `LN`, `INSTALL`, `MKDIR`, `BINDIR`, `CTAGS`, and `ETAGS`. It sets hardening/build flags in `FOPTS`, `WOPTS`, `CFLAGS`, and `LDFLAGS`, and package variables `NAME`, `DIRS`, `FILES`, `CEXT`, `TARBALL`, and `TAROPTS`.

## Control Flow
The fragment allows environment or command-line overrides, configures compiler flags, defines `install` to install `rtla`, strip it, and create `osnoise`, `hwnoise`, and `timerlat` symlinks. `doc`, `doc_clean`, and `doc_install` delegate to `DOCSRC`. `tarball` cleans, creates a versioned staging tree, copies sources/docs/standalone makefiles, archives it, and removes staging.

## Dependencies
It depends on make, install tools, documentation source in `Documentation/tools/rtla/`, kernel version information, and the including Makefile's `RTLA`, `VERSION`, and `DOCSRC` variables. Tag targets depend on ctags.

## Integration Points
The main RTLA Makefile includes this fragment for installation and distribution behavior. `Makefile.standalone` also includes it after setting standalone `VERSION` and library flags.

## Risks
`install` removes existing command-name files before symlink creation, so a mistaken `DESTDIR` or `BINDIR` could overwrite unrelated tools. The tarball target runs `clean` first and copies documentation from a relative kernel-tree path; standalone or moved trees can fail if that layout is absent.

## Test/Build Signals
Signals include `make install DESTDIR=...`, created symlinks for `osnoise`, `hwnoise`, and `timerlat`, successful `make doc`, and a generated `rtla-$(VERSION).tar.bz2` from `make tarball`.
