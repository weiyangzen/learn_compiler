# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangHost.cpp

## Purpose

`ClangHost.cpp` locates the Clang resource directory LLDB should use for expression parsing and module compilation. It handles normal installs, Swift/LLDB layouts, and Apple framework/toolchain bundles.

## Important APIs and Data Structures

- `VerifyClangPath(...)` checks that a candidate directory exists and logs misses.
- `DefaultComputeClangResourceDirectory(...)` tries resource-dir suffixes relative to LLDB's shared-library directory.
- `ComputeClangResourceDirectory(...)` implements platform-specific discovery.
- `GetClangResourceDir()` caches the computed directory with `llvm::once_flag`.

## Control flow

Non-Apple builds use the default prefix-relative search. Apple builds first detect whether LLDB is inside `LLDB.framework`, then try Xcode app and toolchain Swift Clang locations before falling back to framework resources. The public getter computes once from `HostInfo::GetShlibDir()` and returns the cached `FileSpec`.

## Dependencies

The file depends on Clang version/config utilities, LLVM path/filesystem/threading helpers, LLDB host configuration, `HostInfo`, `FileSystem`, `FileSpec`, and host logging.

## Integration points

`ClangModulesDeclVendor` and `CppModuleConfiguration` use `GetClangResourceDir()` to add `-resource-dir` and resource includes for expression/module parsing. Correct discovery is required for builtin headers and Clang module maps.

## Risks

Install-layout assumptions can break packaged or relocated LLDB builds. `verify=false` mode intentionally returns the first candidate for tests, while production callers generally verify. Cached results mean changes to the filesystem after first use are not observed.

## Test/Build Signals

Signals include expression parsing finding builtin Clang headers, module builds using the expected resource directory, host-log diagnostics for missing paths, and platform-specific tests for framework/toolchain layouts.
