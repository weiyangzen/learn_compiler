# Research: sources/gcc/zlib/os400/zlib.inc

## Purpose
This file is an ILE RPG include that exposes the zlib API, constants, and stream structures to OS/400 RPG programs. It adapts zlib’s C header surface into RPG declarations, including explicit workarounds for macro-based initialization APIs that RPG cannot express directly.

## Important APIs/Data Structures
The file defines version constants (`ZLIB_VERSION`, `ZLIB_VERNUM`), status/flush/compression constants, scalar aliases such as `z_streamp`, `gzFile`, `z_off_t`, and `z_off64_t`, and the `z_stream` data structure with RPG field layout. It declares a broad API surface: buffer compression (`compress`, `compress2`, `uncompress`, `uncompress2`), gzip I/O (`gzopen`, `gzread`, `gzwrite`, `gzseek`, `gzoffset`, `gzclose`, etc.), stream lifecycle (`deflateInit`, `inflateInit`, `deflateInit2`, `inflateBackInit`, `inflateResetKeep`, `deflateResetKeep`), checksum functions, and misc helpers like `zlibVersion`, `zError`, `inflateValidate`, and `inflateCodesUsed`.

## Control Flow
As a header, the file has no runtime flow, but it does define compile-time selection paths. The include guard prevents repeated inclusion, `LARGE_FILES` switches several declarations to `*64` variants, and the opening warning explains that macro-based C entry points like `inflateInit()` and `deflateInit()` must be called in RPG with explicit `ZLIB_VERSION` and `%size(z_stream)` arguments because RPG cannot expand the zlib C macros.

## Dependencies
This include depends on an OS/400 zlib service program exposing the named `extproc()` procedures and on the build/install script that copies the member into the OS/400 source file and links it into the IFS include directory. It also assumes RPG syntax and type semantics that match the declared buffer, pointer, and procedure-pointer layouts.

## Integration Points
`zlib.inc` is the language-interop contract between the OS/400 zlib build and RPG consumers. It mirrors `zlib.h` closely enough for application portability while encoding OS/400-specific details like string passing, pointer-based varsize buffers, and alternate large-file entry points.

## Risks
This file must remain synchronized with zlib’s evolving C API; otherwise RPG consumers will silently miss newer functions or call signatures. The special handling for init macros is a recurring footgun, since callers must supply extra arguments manually. Structure layout drift is another risk because `z_stream` must stay binary-compatible with the compiled service program.

## Test/Build Signals
There is no standalone test target in the file. Good signals are that the OS/400 build installs `ZLIB.INC.MBR`, RPG callers can compile against these declarations, and stream initialization calls succeed when the required explicit version and structure-size arguments are supplied.
