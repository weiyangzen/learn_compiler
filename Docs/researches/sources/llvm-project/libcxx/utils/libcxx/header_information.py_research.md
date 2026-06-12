# Research: sources/llvm-project/libcxx/utils/libcxx/header_information.py

## Purpose
This module centralizes libc++ header discovery and header policy metadata for generators, module support, lit tests, and IWYU mappings.

## Important APIs and Data Structures
`Header` wraps a path relative to `libcxx/include` and supports classification methods: `is_public()`, `is_internal()`, `is_C_compatibility()`, `is_cstd()`, `is_experimental()`, `has_cxx20_module()`, `is_cxx03_frozen_header()`, and `is_in_modulemap()`. It is orderable, hashable, and comparable with strings.

Global lists include `all_headers`, `public_headers`, `module_headers`, and `module_c_headers`. Policy tables include `headers_not_available`, `header_restrictions`, `lit_header_restrictions`, `lit_header_undeprecations`, and `mandatory_inclusions`.

## Control Flow
At import time, the module computes `libcxx_root`, `libcxx_include`, scans the include tree with `rglob("[_a-z]*")`, filters non-header build files, adds generated headers `__config_site` and `__assertion_handler`, then derives public/module header lists. The remaining dictionaries are static metadata.

## Dependencies
It depends on Python `pathlib` and `functools`. It depends on the libc++ source tree layout and the include directory existing relative to this file.

## Integration Points
`generate_iwyu_mapping.py`, `generate_libcxx_cppm_in.py`, feature-test macro generation, module tests, and other libc++ scripts consume these lists and restrictions. The module is the shared source of truth for not-yet-available standard headers and module eligibility.

## Risks
Import-time scanning means consumers see the current filesystem state, including generated or missing headers. Classification rules are convention-based, especially public headers being those without `__` and not under `ext/`. Stale `headers_not_available` or `header_restrictions` entries can break generated modules or tests.

## Test/Build Signals
Signals include successful import, valid generated IWYU/module files, module build success, and header tests respecting `lit_header_restrictions` and deprecation flags. Header additions should produce reviewed diffs in generated artifacts that consume these globals.
