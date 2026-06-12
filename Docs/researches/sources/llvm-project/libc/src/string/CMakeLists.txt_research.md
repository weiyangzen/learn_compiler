# Research: sources/llvm-project/libc/src/string/CMakeLists.txt

## Purpose
- Build manifest for the `sources/llvm-project/libc/src/string` component. It declares LLVM libc targets and dependency wiring for 25 target(s) in this source subset.
- Source size: 566 line(s).

## Important APIs/Data Structures
- Build declarations: `memory_utils`, `string_utils`, `allocating_string_utils`, `memccpy`, `mempcpy`, `memmem`, `memchr`, `memrchr`, `stpcpy`, `stpncpy`, `strcat`, `strchr`, `strchrnul`, `strcmp`, `strcasestr`, `strcoll`, `strcoll_l`, `strcpy`, `strcspn`, `strdup`, `strerror`, `strerror_r`, `strlcat`, `strlcpy`, `... 18 more`.

## Control Flow
- Structural signals: if: 4.
- Notable helper calls/macros observed: `function`, `add_implementation`, `endfunction`, `add_memcmp`, `else`, `endif`, `add_memcpy`, `add_memmove`, `add_memset`.
- CMake control flow wires targets, conditional platform branches, and dependencies rather than runtime behavior.

## Dependencies
- No C/C++ include directives in this file.
- Build dependency tokens include: `string_utils`, `string_utils.h`, `libc.hdr.types.size_t`, `libc.hdr.stdint_proxy`, `libc.src.__support.CPP.type_traits`, `libc.src.__support.common`, `libc.src.string.memory_utils.inline_memcpy`, `allocating_string_utils`, `allocating_string_utils.h`, `.memory_utils.inline_memcpy`, `libc.src.__support.CPP.optional`, `memccpy`, `memccpy.cpp`, `memccpy.h`, `mempcpy`, `mempcpy.cpp`, `mempcpy.h`, `memmem`, `memmem.cpp`, `memmem.h`, `... 121 more`.

## Integration Points
- CMake target(s): `memory_utils, string_utils, allocating_string_utils, memccpy, mempcpy, memmem, memchr, memrchr, stpcpy, stpncpy, strcat, strchr` ...

## Risks
- conversion errors must set libc errno and end pointers exactly as the C/POSIX contract expects.

## Test/Build Signals
- uses LLVM libc CMake target macros with 25 target declaration(s).
- contains explicit compile options in the build manifest.
- no tests were run for this research pass; validation is source/build-graph inspection only.
