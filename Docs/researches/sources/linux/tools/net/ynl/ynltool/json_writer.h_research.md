# Research: sources/linux/tools/net/ynl/ynltool/json_writer.h

## Purpose

`json_writer.h` declares the opaque JSON writer API used by `ynltool`.

## Important APIs and Data Structures

The header defines opaque `json_writer_t` and prototypes for lifecycle, formatting, primitive value emission, field emission, and collection emission. It also declares printf-format attributes for formatted JSON value helpers.

## Control Flow

There is no implementation control flow in the header. Callers create a writer, optionally enable pretty mode, emit balanced arrays/objects and values, then destroy the writer.

## Dependencies

It includes `stdbool.h`, `stdint.h`, `stdarg.h`, and `stdio.h`. The implementation depends on the prototypes and opaque type boundary defined here.

## Integration Points

`main.h` includes this header and exposes a global `json_writer_t *json_wtr` for subcommands. `main.c`, `page-pool.c`, and `qstats.c` call the declared functions.

## Risks

The API relies on callers balancing object/array starts and ends. The declared `jsonw_err_handler_fn` is not used by the implementation in this file set, so it may be legacy or reserved surface.

## Test and Build Signals

Signals are clean compilation of all `ynltool` objects, compiler checking of printf-format calls, and valid JSON from all code paths using this API.
