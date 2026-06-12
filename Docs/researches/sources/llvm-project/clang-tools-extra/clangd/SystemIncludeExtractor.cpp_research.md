# Research: sources/llvm-project/clang-tools-extra/clangd/SystemIncludeExtractor.cpp

## Purpose

`SystemIncludeExtractor.cpp` implements clangd's trusted-driver probing for implicit system include paths and target triples. Given allowlisted query-driver globs, it executes GCC-compatible drivers with verbose preprocessing flags, parses their include search list and target, and injects discovered `-isystem` paths plus an inferred `--target=` into compile commands.

The file exists because many compiler drivers add system include paths implicitly, while clangd needs those paths explicitly in its Clang invocation.

## Important APIs/Data Structures

- `DriverInfo`: extracted `SystemIncludes` and `Target`.
- `DriverArgs`: normalized/cached query inputs derived from a `tooling::CompileCommand` and file path, including driver, language, standard include flags, sysroot/isysroot, target, stdlib, and specs flags.
- `DenseMapInfo<DriverArgs>`: enables memoization keyed by driver/query-relevant arguments.
- `parseDriverOutput()`: parses `#include <...> search starts here:`, `End of search list.`, and `Target:` lines.
- `extractSystemIncludesAndTarget()`: validates allowlist, runs the driver, parses output, optionally removes driver builtin headers, and returns `DriverInfo`.
- `addSystemIncludes()` and `setTarget()`: mutate compile commands with extracted information.
- `convertGlobToRegex()` / `convertGlobsToRegex()`: turn user query-driver globs into a regex allowlist.
- `SystemIncludeExtractor`: callable object that wraps memoized extraction.
- `getSystemIncludeExtractor()`: public factory returning `SystemIncludeExtractorFn` or `nullptr`.

## Control Flow

`getSystemIncludeExtractor()` returns no extractor when no globs are configured. Otherwise it creates a `SystemIncludeExtractor` with a regex converted from the globs.

When invoked for a compile command, `SystemIncludeExtractor::operator()` builds `DriverArgs`. It normalizes relative driver paths against the compile command directory, extracts query-relevant flags, downgrades `objective-c++-header` to `c++-header`, and infers language from the file extension if needed. Empty language aborts extraction.

The memoized extraction resolves non-absolute drivers through `PATH`, validates the real or dot-stripped path against the allowlist regex, executes `$driver -E -v <rendered args> -`, captures stderr, parses include paths and a valid Clang target, and optionally removes queried builtin headers when config says clangd should use its own builtin headers. The resulting include paths are inserted as `-isystem` before `--`, and target is appended only if the original command lacks an explicit target.

## Dependencies

This file depends on clangd compile-command/config/global-CDB support, logging, threading memoization, tracing, Clang diagnostics and target validation APIs, Clang driver file-type classification, LLVM filesystem/path/program/regex/memory-buffer utilities, and `tooling::CompileCommand`.

## Integration Points

- Returned extractor functions are installed into compile-command adjustment flows.
- `Config::current().CompileFlags.BuiltinHeaders` controls whether queried builtin headers are kept or removed.
- User-provided query-driver globs are the security boundary for arbitrary driver execution.
- Extracted `--target=` and `-isystem` flags feed later compiler invocation construction and parsing.
- Memoization avoids repeatedly executing the same driver query for identical relevant arguments.

## Risks

- This code executes external binaries, so the allowlist regex is critical and extraction is disabled when no globs are supplied.
- Parsing assumes GCC-compatible verbose output markers; non-compatible drivers will fail extraction.
- Target extraction only accepts targets Clang can construct via `TargetInfo`.
- `addSystemIncludes()` has a FIXME for `--driver-mode=cl`; injected `-isystem` may not be correct for all driver modes.
- The cache key must include every flag that can affect include search paths; omissions would reuse wrong include paths.
- Language inference from file extension can fail, disabling extraction.

## Test/Build Signals

Tests should cover `DriverArgs` parsing for `-x`, standard include suppression, sysroot/isysroot, target, stdlib, specs, relative drivers, language inference, allowlist glob conversion, parse success/failure for driver output, invalid target rejection, builtin-header removal policy, command mutation before `--`, and memoization behavior.

Build failures typically come from changes in LLVM process execution, regex/path APIs, Clang target creation, or compile-command structures.
