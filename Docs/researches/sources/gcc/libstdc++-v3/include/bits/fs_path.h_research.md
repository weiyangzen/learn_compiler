# Research: sources/gcc/libstdc++-v3/include/bits/fs_path.h

## Purpose
`fs_path.h` implements the core `std::filesystem::path` abstraction and the `filesystem_error` exception type. It is the normalization, encoding-conversion, decomposition, comparison, and iteration layer that every other filesystem header depends on.

## Important APIs/Data Structures
- `class path`: owns the native pathname string in `_M_pathname` and a parsed component cache in `_M_cmpts`.
- Path source constraints in `namespace __detail`: `__is_encoded_char`, `__is_path_src`, `_Path`, `_Path2`, `__effective_range`, `__string_from_range`, and character-type filters used to constrain constructors and appends.
- Conversion helpers: `_S_convert`, `_S_convert_loc`, and `_S_str_convert`, which map user-provided character sequences into the platform-native `value_type`.
- Component model:
  `path::_Type` classifies path forms, `path::_Cmpt` stores parsed components, and `path::_List` owns the component sequence or compact type-tagged representation.
- Public decomposition and generation APIs: `root_name`, `root_directory`, `root_path`, `relative_path`, `parent_path`, `filename`, `stem`, `extension`, `lexically_normal`, `lexically_relative`, `lexically_proximate`.
- `class path::iterator`: iterates over parsed components rather than raw characters.
- `class filesystem_error`: `std::system_error` subclass that carries one or two offending paths via shared implementation storage.
- `hash<filesystem::path>` specialization and, under newer standards, formatter support.

## Control Flow
- Construction first converts the source sequence into `string_type`, then immediately calls `_M_split_cmpts()` to parse and cache components.
- Assignment and mutation keep `_M_pathname` and `_M_cmpts` synchronized; `clear`, `operator/=`, `append`, `concat`, `replace_filename`, and `replace_extension` all eventually rebuild or adjust the parsed component list.
- Source adaptation is chosen at compile time:
  contiguous sources become `string_view`-style ranges where possible, non-contiguous iterator ranges are materialized into strings, and locale-taking overloads are restricted to `char` sources because they perform encoding conversion.
- Comparison routes through `_S_compare`, which is defined after `path::iterator` is complete so lexical comparison can operate on parsed components instead of only the native string.
- Iteration and decomposition rely on `_M_cmpts`, meaning the parser is a central internal control point for path semantics such as root handling, filename extraction, and extension detection.

## Dependencies
- Includes locale, stream, codecvt, string-view, system-error, algorithm, pair, locale-conversion, smart-pointer, and concurrency support.
- Depends on filesystem declarations from `fs_fwd.h`.
- Uses `std::__detail`/libstdc++ internals for SFINAE, iterator normalization, locale conversion, and shared implementation management.
- Platform behavior is conditioned by `_GLIBCXX_FILESYSTEM_IS_WINDOWS`, changing `path::value_type` and separator semantics.

## Integration Points
- `fs_ops.h` consumes `path` as the operand type for every filesystem action.
- `fs_dir.h` stores `path` inside `directory_entry`, and many directory APIs return or compare paths.
- `filesystem_error` is the exception vehicle used by operational filesystem code when not using `error_code` overloads.
- `hash_value(path)` and `std::hash<filesystem::path>` connect this type to unordered containers, while formatter support connects it to C++26 formatting.

## Risks
- Encoding conversion is complex and platform-specific; especially on Windows and in `char8_t` configurations, mistakes can produce lossy conversions, dangling views, or ABI mismatches.
- The component cache `_M_cmpts` must stay coherent with `_M_pathname`; any missed resplit after mutation would corrupt decomposition, iteration, and comparison behavior.
- Lexical path operations are intentionally syntactic, not filesystem-aware, so consumers can misinterpret them as checking the real filesystem.
- The header balances compact internal storage and many feature-guarded overloads, which increases the chance of subtle template-selection or ABI regressions.

## Test/Build Signals
- Gated on C++17, with comparison, formatting, and some string APIs expanding under later standard levels.
- Contains explicit support for defect resolution 3657 (`std::hash<std::filesystem::path>`), signaling conformance fixes in this area.
- Heavy use of constrained templates and platform macros means build coverage should span POSIX/Windows and `char8_t` on/off configurations.
