# Research: sources/llvm-project/clang-tools-extra/clangd/CompileCommands.cpp

## Purpose
This file adapts external compile commands for clangd. It detects host toolchain paths, rewrites commands to parse a requested file, applies user-configured flag edits, injects resource/sysroot flags, resolves the driver path, strips unsupported or requested arguments, and renders argv lists for logs/diagnostics.

## Important APIs and Data Structures
Implemented public APIs are `CommandMangler::detect()`, `CommandMangler::forTests()`, `CommandMangler::operator()`, `ArgStripper::strip()`, `ArgStripper::process()`, and `printArgv()` overloads. Internal helpers include `queryXcrun()`, `resolve()`, `detectClangPath()`, `detectSysroot()`, `detectStandardResourceDir()`, `resolveDriver()`, `getArgCount()`, `getDriverMode()`, `getModes()`, and `ArgStripper::rulesFor()`. `ArgStripper::Rule` encodes option spelling, driver-mode mask, priority, and exact/prefix argument counts.

## Control Flow
`CommandMangler::detect()` probes clang path, resource directory, and Apple SDK sysroot when applicable. `operator()` parses the command with clang's driver option table, drops extra architecture flags when multiple `-arch` entries appear, removes old inputs and `--` payloads, appends `-- <target file>`, transfers compile command language when the original input extension differs, applies `Config::current().CompileFlags.Edits`, runs the system include extractor before driver-mode target injection, removes save-temps flags, inserts `-resource-dir` and `-isysroot` before `--` when absent, and resolves argv[0] with memoization. `ArgStripper::rulesFor()` builds a static option-spelling table from `Options.inc`; `process()` then scans arguments in-place, matching configured rules in GCC/CL/cc1 mode and removing associated values including `-Xclang` wrapped forms.

## Dependencies
The implementation depends on clang driver option tables, `CompilerInvocation` resource path discovery, `tooling::transferCompileCommand()`, clangd `Config::current()`, system include extraction hooks, LLVM program/path/filesystem utilities, tracing/logging, and generated `clang/Options/Options.inc`.

## Integration Points
Compilation database commands flow through `CommandMangler` before parsing, preamble building, AST building, and completion. `ConfigCompile.cpp` produces `CompileFlags.Edits` using `ArgStripper`, so config-driven `Compiler`, `Add`, and `Remove` settings are applied here. Query-driver/system include extraction is sequenced in this file so extracted includes reflect user compiler config but avoid clang-only target flags.

## Risks
Command rewriting is order-sensitive. System include extraction must occur after config edits but before driver resolution and clang-specific target/mode additions. Removing inputs and appending `-- file` can alter semantics for exotic driver wrappers. Multi-arch stripping is a necessary compromise but may choose the wrong architecture unless config adds one back. The static `ArgStripper` table reimplements option parsing rules and can drift from clang's driver. Resolving generic `gcc`/`g++` near detected clang improves hermeticity but can surprise users with non-clang toolchains.

## Test and Build Signals
Tests should cover command transfer from `.cc` to headers, `--` handling, input stripping, multiple/single `-arch`, resource-dir/sysroot insertion, config add/remove/compiler edits, query-driver sequencing, clang-cl and `-Xclang` stripping, wildcard literal removals, quoting in `printArgv()`, and symlink/no-canonical-prefix driver resolution. Build failures often indicate clang option table or driver API changes.
