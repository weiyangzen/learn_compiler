# Research: sources/llvm-project/bolt/tools/binary-analysis/binary-analysis.cpp

## Purpose
This source implements `llvm-bolt-binary-analysis`, a generic analysis-mode frontend built on BOLT rewrite infrastructure.

## Important APIs/data structures
Important APIs include `RewriteInstance::create`, `RewriteInstance::run`, `opts::BinaryAnalysisMode`, `BinaryAnalysisCategory`, LLVM target initialization macros from `TargetConfig.def`, and LLVM object `createBinary`.

## Control flow
`main` installs stack tracing, resolves the executable path, initializes all BOLT targets, parses command-line options, sets binary-analysis mode, validates the input, loads an object, and runs a `RewriteInstance` for ELF inputs.

## Dependencies
It depends on BOLT rewrite utilities, command-line option definitions, LLVM target registry, object readers, virtual file system support, and signal/managed-static handling.

## Integration points
The tool reuses `RewriteInstance` as the central analysis driver while setting `opts::BinaryAnalysisMode` to alter behavior from full rewriting.

## Risks
Non-ELF inputs are silently ignored after loading because only the ELF branch has behavior. Option visibility is limited to `BinaryAnalysisCategory`.

## Test/build signals
The build must link target initializers and BOLT rewrite libraries. Runtime failures are reported through `report_error`.
