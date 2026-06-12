# Research: sources/llvm-project/libcxx/src/typeinfo.cpp

## Purpose
Provides libc++ `std::type_info` out-of-line definitions for Microsoft ABI configurations and fallback destructor definitions.

## Important APIs/Data Structures
Defines `std::type_info::__compare`, `name`, `hash_code`, and sometimes `~type_info`. Microsoft ABI code reads `__data.__decorated_name`.

## Control Flow
Under Microsoft ABI without VCRuntime, comparison first checks metadata address and otherwise compares decorated names. `hash_code` computes an FNV-style hash over the name and folds on 64-bit. The destructor is emitted when no separate ABI library provides it.

## Dependencies
Uses `<typeinfo>` and conditionally `<string.h>`.

## Integration Points
Supports RTTI operations, `typeid`, and code using `type_info` under selected ABI configurations.

## Risks
ABI macro mismatch, decorated-name layout assumptions, hash stability, and duplicate or missing destructor definitions are sensitive.

## Test/Build Signals
Signals include RTTI tests, Microsoft ABI builds, `type_info::name` and `hash_code` behavior, and link tests across ABI library configurations.
