# Research: sources/llvm-project/lldb/source/API/CMakeLists.txt

## Purpose
This CMake file defines how LLDB builds and packages the public `liblldb` API library. It configures source files, generated headers, script-language wrappers, symbol exports, Clang resource handling, header staging, framework header fixups, and framework cleanup dependencies.

## Important APIs/data structures
The central target is `liblldb`, created with `add_lldb_library(... SHARED ...)` over the `SB*.cpp` API sources and `SystemInitializerFull.cpp`. Supporting targets include `lldb-sbapi-dwarf-enums`, `liblldb-header-staging-dir`, `liblldb-header-staging`, and framework fixup targets. Important variables include `LLDB_ALL_PLUGINS`, `option_framework`, `option_install_prefix`, `sb_languages_file`, `lldb_header_staging_dir`, `generated_public_headers`, `root_public_headers`, and `lldb_staged_headers`.

## Control flow
The file first handles framework and Python module-visibility options, then declares a custom command to generate `SBLanguages.h` from `Dwarf.def`. It builds `liblldb` with API sources, LLDB component libraries, plugins, and `Support`. Depending on scripting options, it adds Python/Lua wrappers. It configures symbol exports differently for non-Windows, Windows with private exports, or custom export files. It then stages public headers into the build include directory, optionally strips SWIG sections with `unifdef`, runs framework header fixups when building a framework, generates version-fixed `lldb-defines.h`, and wires framework cleanup into install targets.

## Dependencies
It depends on LLDB CMake helper functions/macros such as `add_lldb_library`, `add_python_wrapper`, `add_lua_wrapper`, `add_llvm_symbol_exports`, `get_host_tool_path`, and `remove_module_flags`. It invokes Python scripts `generate-sbapi-dwarf-enum.py`, `msvc_extract_private_symbols.py`, `framework-header-fix.py`, and `version-header-fix.py`. It links many LLDB component libraries plus `${LLDB_ALL_PLUGINS}` and may depend on `clang-resource-headers`.

## Integration points
This is the integration point between LLDB's C++ SB API implementation files and the produced shared library/framework. It also connects public headers under `include/lldb`, generated `SBLanguages.h`, framework packaging, Clang resource directories, and install targets.

## Risks
Symbol export configuration has platform-specific behavior and can expose unstable private APIs when requested. Header staging depends on generated files, `unifdef`, and script outputs; ordering mistakes can break installed headers. Standalone builds need the Clang resource symlink unless building a framework. Windows private-symbol extraction filters plugin libraries to avoid export limits but still depends on accurate target/link metadata.

## Test/build signals
Primary signals are successful generation of `SBLanguages.h`, successful `liblldb` compilation/linking, staged headers in `${CMAKE_BINARY_DIR}/include/lldb`, correct framework headers when enabled, and passing install targets. API consumers including the public `SB*.h` headers are the downstream validation.
