# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/copy-constructor-mutates-argument.cpp

## Purpose
This test validates `bugprone-copy-constructor-mutates-argument`, which reports copy constructors and copy assignment operators that mutate the source object.

## Important APIs/Data Structures
Namespaces isolate scenarios for mutable members, move operations, pointer members, nested structs, unrelated temporary objects, member functions, and nested object method calls.

## Control Flow
The file checks direct assignments to `other`, field assignments such as `other.s.x`, and mutating member-function calls. It contrasts these with allowed mutations of `this`, pointees, move sources, and unrelated objects.

## Dependencies
The file is standalone C++ and depends on `%check_clang_tidy`.

## Integration Points
It exercises source-parameter tracking in copy operations, member-expression traversal, distinction between object and pointee mutation, and const/non-const member-function classification.

## Risks
False positives are possible when a pointee is mutated rather than the source object itself. False negatives are possible through indirect member calls or nested aggregate updates.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-copy-constructor-mutates-argument %t`. Expected messages distinguish direct "mutating copied object" from "call mutates copied object".
