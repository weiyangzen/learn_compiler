# Research: sources/gcc/libstdc++-v3/include/bits/fs_fwd.h

## Purpose
`fs_fwd.h` is the foundational declaration header for libstdc++ filesystem support. It establishes the namespace layout, forward declarations, enum classes, bitmask operators, and the core `file_time_type` alias that later filesystem headers build on.

## Important APIs/Data Structures
- Forward declarations for `file_status`, `path`, `filesystem_error`, `directory_entry`, `directory_iterator`, and `recursive_directory_iterator`.
- `struct space_info`: simple POD carrying disk capacity, free space, and available space.
- `enum class file_type`: normalized file-kind taxonomy (`regular`, `directory`, `symlink`, `socket`, `unknown`, `not_found`, etc.).
- `enum class copy_options`, `perms`, `perm_options`, `directory_options`: bitmask configuration types for copy behavior, permission bits, permission update semantics, and iterator traversal behavior.
- `using file_time_type = __file_clock::time_point`: common timestamp type shared across filesystem operations.
- Minimal operational function declarations such as `copy`, `copy_file`, `current_path`, `exists`, `status`, `remove_all`, and `relative`.

## Control Flow
- There is almost no runtime control flow here; the main logic is compile-time API shaping.
- Each enum class gets a full set of constexpr bitwise operators and compound assignments so later headers can treat these configuration types as proper bitmasks without repeating code.
- ABI control is handled by the inline `__cxx11` namespace when `_GLIBCXX_USE_CXX11_ABI` is enabled, so downstream types land in the expected symbol namespace.

## Dependencies
- Includes `<system_error>`, `<cstdint>`, and `<bits/chrono.h>`.
- Relies on standard type traits like `std::underlying_type` for enum bitmask helpers.
- Establishes types later consumed by `fs_path.h`, `fs_dir.h`, and `fs_ops.h`.

## Integration Points
- This header is the contract layer shared by all internal filesystem headers; nearly every later filesystem definition uses the enums and forward declarations from here.
- `directory_options` connects directly to the iterator classes in `fs_dir.h`.
- `copy_options`, `perms`, and `perm_options` are the option vocabulary consumed by the operational API in `fs_ops.h`.
- `file_time_type` aligns status and timestamp APIs across the filesystem subsystem.

## Risks
- Because this header fixes enum values and ABI-visible declarations, changes here are high impact and can break binary compatibility.
- Duplicate declaration drift is a risk: some operational functions are declared here and again in more complete form elsewhere, so signatures must stay synchronized.
- Bitmask operator correctness matters because downstream code expects constexpr composition and exact underlying values for flags.

## Test/Build Signals
- Gated on `__cplusplus >= 201703L`, reflecting C++17 filesystem availability.
- Uses three-way-comparison defaults only when the implementation macro indicates support.
- The `_GLIBCXX_USE_CXX11_ABI` inline namespace is a strong build signal that symbol naming and compatibility are deliberate concerns for this layer.
