# Research: sources/linux/tools/verification/rv/Makefile.rv

## Purpose

`Makefile.rv` supplies compiler/tool defaults and install/documentation targets for the RV tool.

## Important APIs/Data Structures

`allow-override`, `CC`, `AR`, `STRIP`, `PKG_CONFIG`, `FOPTS`, `WOPTS`, `INCLUDE`, `CFLAGS`, `LDFLAGS`, `BINDIR`, and targets `install`, `doc`, `doc_clean`, and `doc_install` are central.

## Control Flow

It sets toolchain defaults unless overridden, selects hardening/warning flags with clang adjustments, defines include and link flags, installs the built `rv` binary, strips it, and delegates documentation targets to `DOCSRC`.

## Dependencies

It depends on standard build tools, optional cross-compile variables, and the documentation makefiles.

## Integration Points

The main RV Makefile includes it to share configuration across build and install targets.

## Risks

Warnings such as format-security are treated strictly. Install strips the destination binary unconditionally through `STRIP`.

## Test/Build Signals

Successful install creates `$(DESTDIR)$(BINDIR)/rv`; doc targets succeed when Documentation tools dependencies are available.
