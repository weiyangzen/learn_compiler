# Research: sources/gcc/libgo/goarch.sh

## Purpose
This script translates a `GOARCH` name plus a requested keyword into architecture metadata used by the libgo build. It centralizes per-architecture properties such as pointer width, alignment, endianness, stack alignment, and instruction quantum so make/configure logic can query them without duplicating a giant case table.

## Important APIs/Data Structures
The key interface is the command-line contract `goarch.sh <goarch> <keyword>`. Internally it uses shell variables like `bigendian`, `family`, `ptrsize`, `int64align`, `maxalign`, `pcquantum`, and `stackalign`, with one large `case $goarch` dispatch that fills them.

## Control Flow
The script first validates arity, initializes default values, then overrides selected fields in a `case` statement for each architecture family. A second `case` on `keyword` prints exactly one requested property and exits nonzero for unknown keywords, which makes misuse obvious in the build.

## Dependencies
It depends only on POSIX shell behavior and the architecture names known to libgo/configure. Downstream callers are expected to pass canonical `GOARCH` tokens like `amd64`, `arm64be`, `mips64le`, or `wasm`.

## Integration Points
Comments tie it directly to `Makefile.am`, and the `family` values are expected to match the architecture-family set defined in `configure.ac`. The runtime and compiler build consume the emitted numeric properties when generating per-target code and headers.

## Risks
Any new or renamed architecture must be added here or the build will silently fall back to defaults like `family=unknown`, which can be dangerous. The values are also policy encoded in shell rather than derived from compiler introspection, so stale alignment or page-size assumptions are a real maintenance risk.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
