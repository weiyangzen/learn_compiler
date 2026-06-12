# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbplatformutil.py

## Purpose
This module hides platform, architecture, compiler, Android device, Darwin runtime, and version-detection details from LLDB tests. It provides common predicates and build dictionary normalization used by `TestBase` and decorators.

## Important APIs/Data Structures
- `check_first_register_readable(test_case)` probes an architecture-specific first register through `test_case.expect()`.
- Android helpers include `_run_adb_command()`, `target_is_android()`, `android_device_api()`, and `match_android_device()`.
- `finalize_build_dictionary(dictionary)` injects `OS`, `HOST_OS`, and Android `PIE` settings for make-based builds.
- `_get_platform_os()`, `getHostPlatform()`, `getPlatform()`, `platformIsDarwin()`, and `getDarwinOSTriples()` derive host and target platform names from triples and Apple SDK settings.
- Darwin helpers locate Main Thread Checker and Backtrace Recording dylibs.
- `_PlatformContext` and `createPlatformContext()` describe shared-library environment variable names, separators, prefixes, and extensions.
- Builder and toolchain helpers include `builder_module()`, `getArchitecture()`, `getLLDBArchitecture()`, `getCompiler()`, `getCompilerVersion()`, `getDwarfVersion()`, `getWindowsVersion()`, `expectedCompilerVersion()`, `expectedCompiler()`, and `xcode15LinkerBug()`.

## Control Flow
Most functions derive data lazily from `configuration`, `lldb.selected_platform`, `lldb.SBPlatform("host")`, or builder plugins. Build setup calls `finalize_build_dictionary()` to add platform variables. Decorators and tests call platform/compiler predicates to decide skips and expectations. Android API detection caches its result on the function object after the first `adb shell getprop` query. `getLLDBArchitecture()` launches the LLDB executable once, parses the `file` command output, and caches the architecture globally.

## Dependencies
The module uses `itertools`, `json`, `re`, `subprocess`, `sys`, `os`, `typing.Optional`, `packaging.version`, and `urllib.parse.urlparse`. LLDB-specific dependencies include `lldb`, `.configuration`, `.lldbtest_config`, `lldbsuite.test.lldbplatform`, `get_builder`, and `lldbutil.is_exe`.

## Integration Points
`lldbtest.py` delegates platform, compiler, architecture, and DWARF version queries to this module. Build plugins are selected through `get_builder(getPlatform())`. Decorators use expected compiler and platform predicates. Remote platform tests rely on selected platform triples, Android URLs, and platform shell commands.

## Risks
Several functions shell out to external tools (`adb`, compiler, `lldb`, `xcrun`, `ld`) and can be slow or environment-sensitive. `finalize_build_dictionary()` indexes `platform_name_to_uname[getPlatform()]`, so unknown platforms can raise. `getCompilerVersion()` parses a generic `version ([0-9.]+)` pattern and may return `unknown` for nonmatching compilers. `isExpectedVersion()` uses substring membership for equality and inequality cases rather than strict parsed-version equality. `xcode15LinkerBug()` catches all exceptions, which avoids test failures but can hide detection problems.

## Test/Build Signals
Signals include successful build dictionary variables, correct skip decisions, successful register readability probes, compiler/version-derived decorator behavior, and absence of external command failures. Android-specific failures show as `LookupError` with adb stdout/stderr. LLDB architecture detection failures usually return `None` or misparsed architecture and can affect later predicates.
