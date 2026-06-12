# Research: sources/gcc/libstdc++-v3/include/experimental/bits/fs_fwd.h

## Purpose
This header is the forward-declaration and enum-definition backbone for libstdc++’s experimental filesystem TS implementation. It establishes the namespace layout, core types, bitmask enums, and a minimal set of function declarations needed by the rest of the filesystem headers.

## Important APIs/Data Structures
It forward-declares `file_status`, `path`, `filesystem_error`, `directory_entry`, `directory_iterator`, and `recursive_directory_iterator`, and defines `space_info`, `file_type`, `copy_options`, `perms`, `directory_options`, and `file_time_type`. It also provides the full family of bitwise operators for `copy_options`, `perms`, and `directory_options`, making those scoped enums behave like bitmask flag sets. Toward the end it declares early operational functions such as `copy`, `copy_file`, `current_path`, `status`, `status_known`, `symlink_status`, `is_regular_file`, and `is_symlink`.

## Control Flow
There is little runtime control flow because this file is mostly declarations and constexpr bitmask helpers. The operator overloads convert enum operands to their underlying type, apply the bitwise operation, and cast back. Namespace control flow matters more here: `v1` is an inline namespace and, under `_GLIBCXX_USE_CXX11_ABI`, an additional inline `__cxx11` ABI-tagged namespace is introduced for relevant types.

## Dependencies
Direct includes are `<system_error>`, `<cstdint>`, and `<bits/chrono.h>`. The file is enabled only for C++11 and later and is documented as an internal header behind `experimental/filesystem`.

## Integration Points
`fs_dir.h` and `fs_ops.h` depend on this header for their shared enums, forward declarations, and `file_time_type`. The inline namespaces and ABI tag are also an integration point with libstdc++’s dual-ABI strategy. The comment explicitly tells users to link with `-lstdc++fs`, which ties these declarations to an out-of-line library component.

## Risks
As a central declaration header, namespace or ABI mistakes here would cascade across the whole experimental filesystem implementation. Bitmask enums also need complete and consistent operator support; missing one would create surprising compilation failures. The TS-era `experimental` namespace means this header is also exposed to version skew against the later standard filesystem implementation.

## Test/Build Signals
The file’s strongest build signals are the `__cxx11` ABI tag namespace and the explicit `-lstdc++fs` remark. Tests should verify flag-combination expressions compile and behave correctly, and that the declared types and namespaces match the definitions provided by the rest of the filesystem TS library.
