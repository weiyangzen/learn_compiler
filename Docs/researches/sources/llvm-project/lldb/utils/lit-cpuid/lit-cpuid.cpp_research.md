# Research: sources/llvm-project/lldb/utils/lit-cpuid/lit-cpuid.cpp

## Purpose
Implements a small command-line helper that reports whether named x86 CPU features are available.

## Important APIs/Data Structures
llvm::sys::getHostCPUFeatures, llvm::StringMap<bool>, llvm::outs, argc/argv.

## Control Flow
main queries host CPU features once, then for each command-line argument prints the feature name followed by 'true' or 'false' based on the map entry.

## Dependencies
Depends on llvm/Support/Host.h and llvm/Support/raw_ostream.h.

## Integration Points
Used by lit tests to gate x86-specific behavior without embedding CPU detection logic in test scripts.

## Risks
Missing feature names default to false through StringMap lookup semantics. It reports host features, not target features.

## Test/Build Signals
Runtime stdout lines of '<feature> true/false' are consumed by lit or test scripts.
