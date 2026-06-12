# Research: sources/llvm-project/compiler-rt/lib/xray/xray_basic_flags.h

## Purpose

`xray_basic_flags.h` declares the option storage and parser registration interface for XRay basic logging mode.

## Important APIs and Data Structures

It defines `BasicFlags` by expanding `xray_basic_flags.inc`, declares `setDefaults()`, global `xray_basic_flags_dont_use_directly`, inline `basicFlags()`, and `registerXRayBasicFlags()`.

## Control Flow

Basic mode startup gets the global flags through `basicFlags()`, initializes defaults, registers fields with the parser, and later logging code reads the parsed values.

## Dependencies

It depends on sanitizer flag parser declarations, XRay never-instrument annotations, and the `XRAY_FLAG` macro list.

## Integration Points

The header is shared between basic flag initialization and `xray_basic_logging.cpp`.

## Risks

The generated struct layout must match registered fields. Accessors are deliberately direct and global, so initialization must precede use.

## Test and Build Signals

Build signals are successful macro expansion and parser registration. Runtime signals are basic logging respecting parsed options.
