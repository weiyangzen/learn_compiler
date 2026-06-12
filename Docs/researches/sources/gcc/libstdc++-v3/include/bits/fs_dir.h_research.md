# Research: sources/gcc/libstdc++-v3/include/bits/fs_dir.h

## Purpose
`fs_dir.h` provides the filesystem directory-facing object model used by `<filesystem>` after the basic enums and forward declarations are in place. It defines `file_status`, `directory_entry`, `directory_iterator`, and `recursive_directory_iterator`, giving libstdc++ the public C++17 directory traversal API and the cached metadata wrapper that iterators yield.

## Important APIs/Data Structures
- `class file_status`: trivial holder for `file_type` and `perms`, with mutators and observers used by the rest of the filesystem layer.
- `class directory_entry`: stores a `filesystem::path` plus a cached `file_type` in `_M_type`. It exposes path queries (`path()`), metadata queries (`exists`, `is_directory`, `file_size`, `last_write_time`, `status`, `symlink_status`), and refresh/assignment operations.
- `struct __directory_iterator_proxy`: post-increment proxy that preserves input-iterator semantics by holding a copied `directory_entry`.
- `class directory_iterator`: single-directory input iterator backed by `std::__shared_ptr<_Dir> _M_dir`.
- `class recursive_directory_iterator`: recursive input iterator backed by `std::__shared_ptr<_Dir_stack> _M_dirs`, with recursion controls `depth()`, `recursion_pending()`, `pop()`, and `disable_recursion_pending()`.
- C++20 range hooks: `begin/end` overloads plus `ranges::enable_borrowed_range` and `enable_view` specializations for both iterator types.

## Control Flow
- `directory_entry` constructors and mutators (`assign`, `replace_filename`) update `_M_path` and immediately call `refresh()`, which caches `symlink_status().type()` into `_M_type`.
- Query methods route either through cached `_M_type` or through `status`/`symlink_status` free functions. `_M_file_type()` avoids redundant filesystem calls when `_M_type` is already known and not `symlink`.
- `directory_iterator` constructors normalize to a private constructor taking `(path, directory_options, error_code*)`. Increment operations are split between throwing `operator++()` and non-throwing `increment(error_code&)`.
- `recursive_directory_iterator` follows the same construction pattern, but traversal state is a shared stack. `operator++`/`increment` advance traversal, `pop` backs out one level, and `disable_recursion_pending` suppresses descent into the current entry’s children.
- Equality is ownership-based: two iterators compare equal when their shared-state pointers have the same ownership identity, which also represents the end iterator.

## Dependencies
- Depends on `fs_fwd.h` types such as `file_type`, `perms`, `directory_options`, `file_time_type`, and `path`.
- Uses free operations declared in `fs_ops.h`, especially `status`, `symlink_status`, `exists`, `file_size`, `hard_link_count`, and `last_write_time`.
- Pulls in `shared_ptr`, `unique_ptr`, RTTI support, and C++20 iterator/ranges support under feature guards.

## Integration Points
- `directory_entry` is the bridge between pure path handling in `fs_path.h` and operational metadata queries in `fs_ops.h`.
- The iterators are the public traversal interface consumed by range-for loops, algorithms, and recursive removal logic; `remove_all` is declared as a friend of `recursive_directory_iterator`, indicating implementation coupling for tree walks.
- Explicit `extern template` declarations for shared pointer instantiations tie this header to library object code and ABI expectations around `_Dir` and `_Dir_stack`.

## Risks
- `directory_entry` caches only `file_type`, not full status; stale cache behavior is possible when filesystem contents change between refresh and query.
- Iterator equality depends on shared-state identity rather than path equivalence, so separately opened iterators over the same directory are intentionally unequal.
- `function_ref`-style ownership is not involved here; instead, iterators share mutable state via `shared_ptr`, which makes aliasing semantics important when copies are incremented independently.
- Recursive traversal must respect `skip_permission_denied` and symlink-following options correctly in out-of-line definitions; mistakes there would surface as traversal loops, skipped nodes, or unexpected exceptions.

## Test/Build Signals
- Entire header is gated on `__cplusplus >= 201703L`; additional range/sentinel behavior is gated on C++20 feature macros.
- Comments reference defect resolutions 3171, 3480, 3719, and 3480, which signal standards-conformance pressure points around streaming, ranges, and sentinel compatibility.
- The `extern template` declarations mean mismatched lock-policy or ABI settings should fail at link time rather than silently diverging at runtime.
