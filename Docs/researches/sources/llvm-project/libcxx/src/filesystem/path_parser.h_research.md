# Research: sources/llvm-project/libcxx/src/filesystem/path_parser.h

## Purpose
This header defines the internal path lexer used by libc++ filesystem path operations. It presents a bidirectional state machine over a `path::__string_view`, splitting a native path into root name, root directory, filenames, and trailing separator pseudo-elements.

## Important APIs and Data Structures
The key type is `parser::PathParser`, with `ParserState` values mapped to `path::iterator` states: `PS_BeforeBegin`, `PS_InRootName`, `PS_InRootDir`, `PS_InFilenames`, `PS_InTrailingSep`, and `PS_AtEnd`. It exposes `CreateBegin`, `CreateEnd`, `peek`, `increment`, `decrement`, `operator*`, `operator bool`, `operator++`, `operator--`, `atEnd`, `inRootDir`, `inRootName`, and `inRootPath`.

Support APIs include `isSeparator`, `isDriveLetter`, `separate_filename`, and `createView`. Internal pointer helpers consume separators, names, drive letters, network roots, and root names in forward or backward direction.

## Control Flow
Forward parsing starts before begin, optionally consumes a Windows root name, then a root directory, then filename elements separated by one or more separators. Consecutive trailing separators become a `PS_InTrailingSep` state whose preferred element is the empty string. Backward parsing starts at end, detects trailing separators or final names, and reconstructs the previous parser state by scanning toward the beginning.

`operator*` returns the preferred representation of the current element: root directories normalize to `/` or `\`, trailing separators return an empty view, and root names/filenames return their raw entries. `separate_filename` splits stem and extension while preserving `"."`, `".."`, empty filenames, leading-dot filenames, and no-extension cases.

## Dependencies
The header depends on `<filesystem>`, `<utility>`, `<cstddef>`, libc++ config and unreachable helpers, and local `format_string.h` for path-string macros. Windows behavior is conditional on `_LIBCPP_WIN32API`.

## Integration Points
`path.cpp` uses `PathParser` for decomposition, normalization, relative path computation, comparison, hashing, and path iterators. `operations.cpp` uses it to walk paths backward in `__weakly_canonical`. Parser state values must remain ABI-compatible with `path::iterator::_ParserState`, which is why the enum aliases iterator constants.

## Risks
The implementation uses raw pointers into `string_view_t`, including sentinel positions one before the front and one after the back, so empty paths and boundary transitions are delicate. Windows parsing changes semantics by recognizing drive letters and network roots. Any change to iterator state values, separator rules, or trailing separator representation can ripple through comparison, hashing, and decomposition.

## Test and Build Signals
Good tests include empty paths, root-only paths, multiple separators, trailing separators, drive roots, UNC roots, filename extension edge cases, forward/backward iterator symmetry, and root-path detection. Build checks must cover POSIX and Windows configurations because root-name parsing is compiled out on POSIX.
