# Research: sources/linux/tools/verification/rv/Makefile.config

## Purpose

`Makefile.config` validates RV external library dependencies and appends their compiler/linker flags.

## Important APIs/Data Structures

`LIBTRACEEVENT_MIN_VERSION`, `LIBTRACEFS_MIN_VERSION`, `lib_setup`, feature checks, `STOP_ERROR`, `LIB_INCLUDES`, `LDFLAGS`, and `EXTLIBS` are key variables.

## Control Flow

It checks libtraceevent and libtracefs availability, verifies minimum versions with pkg-config, records detected config symbols, appends cflags/libs, and errors out if required dependencies are absent or too old.

## Dependencies

It depends on kernel tools feature-check macros and `pkg-config` metadata for libtraceevent and libtracefs.

## Integration Points

The main RV Makefile includes it for real build targets so `rv` links against tracing libraries.

## Risks

Version checks are shell-driven and can fail if pkg-config paths are incomplete. Missing libraries are fatal even if only part of the tool would be used.

## Test/Build Signals

Build output explicitly reports missing or too-old libraries; success adds traceevent/tracefs flags to the final link.
