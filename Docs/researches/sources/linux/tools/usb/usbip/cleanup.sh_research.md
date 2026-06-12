# Research: sources/linux/tools/usb/usbip/cleanup.sh

## Purpose

`cleanup.sh` removes generated Autotools artifacts from the usbip directory.

## Important APIs/Data Structures

The script defines a `FILES` list of generated paths and conditionally runs `make distclean` when a readable `Makefile` exists.

## Control Flow

It runs `make distclean` if possible, then recursively removes known generated files and directories with verbose output.

## Dependencies

It depends on `make`, `rm`, and the generated file layout produced by `autogen.sh`/`configure`.

## Integration Points

It is used by developers to return the usbip Autotools tree to source-only state.

## Risks

The removal list is broad and recursive; running from the wrong directory would remove paths relative to that directory. It does not validate whether files are user-modified.

## Test/Build Signals

After running, generated Autotools files should be absent and a subsequent `./autogen.sh && ./configure` should recreate them.
