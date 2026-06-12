# Research: sources/llvm-project/libcxx/lib/abi/CMakeLists.txt

## Purpose
This CMake file defines libc++ ABI list target generation and ABI conformance checking for the shared library build.

## Important APIs/Data Structures
- `cxx_abi_list_identifier(result, triple, abi_library, abi_version, unstable, exceptions, new_delete_in_libcxx)` normalizes ABI-affecting properties into an abilist filename stem.
- `check-cxx-abilist` compares the built `cxx_shared` library against an existing ABI list using `utils/sym_diff.py`.
- `generate-cxx-abilist` emits a new ABI list using `utils/generate_abi_list.py`.
- CMake commands/functions observed: `function(cxx_abi_list_identifier)`, `set(abi_properties)`, `set(${result})`, `set(triple)`, `set(abi_list_file)`, `add_custom_target(check-cxx-abilist)`, `add_custom_target(generate-cxx-abilist)`.

## Control Flow
- Selects the target triple from `CMAKE_CXX_COMPILER_TARGET` or `LLVM_DEFAULT_TARGET_TRIPLE`.
- Normalizes versioned Darwin, FreeBSD, and AIX triple spellings, then appends ABI library, ABI version, stability, exception mode, and new/delete ownership.
- If `cxx_shared` exists, the file adds check/generate targets; if an abilist for the computed identifier is absent, only generation is available and CMake reports that checking is unavailable.

## Dependencies
- Depends on CMake variables `LIBCXX_CXX_ABI`, `LIBCXX_ABI_VERSION`, `LIBCXX_ABI_UNSTABLE`, `LIBCXX_ENABLE_EXCEPTIONS`, and `LIBCXX_ENABLE_NEW_DELETE_DEFINITIONS`.
- Depends on Python 3 and libc++ utility scripts `sym_diff.py` and `generate_abi_list.py`.
- Depends on the `cxx_shared` target for actual library symbol extraction.

## Integration Points
- Integrates the built shared libc++ library with checked-in ABI list files named by configuration.
- Provides build targets used by release and CI workflows to detect exported-symbol drift.

## Risks
- Incorrect triple normalization or ABI property encoding can select the wrong baseline file.
- Static-only builds intentionally skip these targets, so ABI drift is not detected through this path.
- Changing ABI-affecting CMake options without regenerating the matching abilist can produce false failures or missing checks.

## Test/Build Signals
- Build signal: configuring with `TARGET cxx_shared` should create `generate-cxx-abilist` and, when the file exists, `check-cxx-abilist`.
- Test signal: running `check-cxx-abilist` should compare only stdlib symbols and fail on unexpected exported symbol changes.
