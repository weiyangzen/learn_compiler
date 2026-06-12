# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/test_categories.py

## Purpose

`test_categories.py` defines the canonical LLDB test category names and validates category selections requested by the test runner.

## Important APIs and Data Structures

- `debug_info_categories` marks debug-info categories and whether they participate in debug-info replication.
- `all_categories` maps category names such as `dwarf`, `dsym`, `lldb-dap`, `fork`, and `watchpoint` to descriptions.
- `unique_string_match(yourentry, list)` expands an unambiguous prefix.
- `is_supported_on_platform(category, platform, compiler_path)` filters platform-specific categories.
- `validate(categories, exact_match)` checks user-provided category names and expands prefixes when allowed.

## Control Flow

Validation iterates over requested categories, optionally expands unique prefixes, reports an explanatory fatal error for unknown or ambiguous entries, and exits the process. Platform support checks use a small category-specific branch table: `dwo` is Linux/FreeBSD, `dsym` and `gmodules` are Apple-family, `pdb` is Windows, and all other categories are treated as generally supported.

## Dependencies

The module depends on `sys` and `lldbsuite.support.gmodules` for compiler capability checks around `-gmodules`.

## Integration Points

The file is consumed by dotest configuration and result filtering. It is also referenced by reporting code that counts failures per category and by decorators or category files that tag tests.

## Risks

Adding a new category without updating `all_categories` causes fatal validation failures. Prefix matching can become ambiguous as the category set grows. Platform support is hard-coded and can lag new platform/compiler support.

## Test/Build Signals

Runner-level signals include successful acceptance of exact category names and unambiguous prefixes, fatal messages for invalid categories, and correct skipping or replication behavior for platform-limited debug-info categories.
