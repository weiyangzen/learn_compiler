# Research: sources/libtool/libltdl/libltdl/lt__dirent.h

## Purpose
This header abstracts directory scanning for libltdl by using native `dirent` support when available and exposing a Windows emulation layer otherwise.

## Important APIs/data structures
- `D_NAMLEN(dirent)` macro normalizes name-length access.
- Native path: includes `<dirent.h>`.
- Windows emulation path defines `struct dirent`, `DIR`, and remaps `opendir`, `readdir`, and `closedir` to `lt__opendir`, `lt__readdir`, and `lt__closedir`.
- Emulated `DIR` stores a search handle, `WIN32_FIND_DATA`, first-read state, and cached `dirent`.

## Control flow
Compile-time preprocessor branching chooses among three modes. If `HAVE_DIRENT_H` is set, the system `dirent` API is used directly. If on Windows without native dirent support, the header declares an emulation ABI and aliases the conventional names to libltdl-local implementations. If neither condition holds, preprocessing intentionally fails with `ERROR - cannot find dirent`.

## Dependencies
- `config.h` or `LT_CONFIG_H` for feature-test macros.
- `lt_system.h`.
- `<windows.h>` on Windows fallback builds.

## Integration points
- Included from `lt__private.h`, making directory traversal available to libltdl internals with a uniform surface.
- Any source that expects `opendir`/`readdir` semantics can compile against this portability layer.

## Risks
- The fallback path relies on macro renaming of standard names, which can surprise code that mixes system and emulated directory APIs.
- Hard compile failure when neither native nor Windows emulation is available makes platform support explicit but unforgiving.
- `LT_FILENAME_MAX` bounds the emulated filename buffer size.

## Test/build signals
- Configure probes that set `HAVE_DIRENT_H` determine whether emulation is used.
- Build failures on unsupported platforms are an intentional signal from the `ERROR - cannot find dirent` branch.
