# Research: sources/linux/sound/pci/asihpi/hpi_version.h

## Purpose

`hpi_version.h` centralizes the ASI HPI driver and library version numbers and provides helpers for packing and unpacking version fields. Firmware loading uses these definitions to reject incompatible DSP images and warn on minor/release mismatches.

## Important APIs and Data Structures

- `HPI_VER` is the packed driver HPI version, currently constructed as `4.14.3`.
- `HPI_VER_STRING` is the dotted string form `"4.14.03"`.
- `HPI_LIB_VER` records the documented library API version, currently `10.4.0`.
- `HPI_VERSION_CONSTRUCTOR(maj, min, r)` packs major, minor, and release bytes into a single integer.
- `HPI_VER_MAJOR(v)`, `HPI_VER_MINOR(v)`, and `HPI_VER_RELEASE(v)` extract version components from a packed value.

## Control Flow

The header has no runtime flow, but its macros are used in version checks. `hpidspcd.c` compares the DSP firmware header version against `HPI_VER`: a different major version is treated as incompatible, while any full-version difference emits a warning.

## Dependencies

This header is standalone except for integer and preprocessor support from the C environment. It is included by `hpidspcd.c`.

## Integration Points

The firmware reader is the direct integration point: `hpi_dsp_code_open()` uses `HPI_VER`, `HPI_VER_MAJOR()`, and the packed constructor's format to validate `struct code_header::version`. Any backend that calls `hpi_dsp_code_open()` indirectly depends on this version contract when bootloading DSP images.

## Risks

Version packing must use decimal literals for fields under ten to avoid accidental octal interpretation, as the comments note. A stale `HPI_VER` can cause valid firmware to warn or incompatible firmware to load if the major version is not changed when the host/DSP protocol changes. Changing the constructor bit layout would invalidate firmware headers.

## Test and Build Signals

Build signals include successful compilation of `hpidspcd.c` and correct macro expansion in constant expressions. Runtime signals include firmware with the same major version loading, incompatible major versions being rejected, and minor/release differences producing warnings rather than boot failure.
