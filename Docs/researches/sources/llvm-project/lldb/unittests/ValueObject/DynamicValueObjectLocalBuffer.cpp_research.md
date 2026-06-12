# Research: sources/llvm-project/lldb/unittests/ValueObject/DynamicValueObjectLocalBuffer.cpp

## Purpose
Tests dynamic ValueObject creation when the dynamic runtime returns a local buffer backed by the parent value's data.

## Important APIs/Data Structures
Language, LanguageRuntime, PluginManager, LLDB_PLUGIN_DEFINE/INITIALIZE/TERMINATE, GetDynamicTypeAndAddress, ValueObjectConstResult, TypeSystemClang, DataExtractor, MockProcess, SubsystemRAII.

## Control Flow
The fixture registers mock language and runtime plugins after creating a Linux target and mock process. The runtime reports a dynamic type with 4-byte size and reuses the parent local buffer. Three tests feed 1-, 8-, and 4-byte buffers and assert dynamic value validity.

## Dependencies
Depends on LLDB plugin manager, platform/script/type-system plugins, ValueObject APIs, TestingSupport Clang utilities, and gtest.

## Integration Points
Exercises the boundary where dynamic language runtimes materialize ValueObjects from host-local data rather than target memory.

## Risks
Plugin registration is global and must be terminated in TearDown. The test assumes the dynamic type size is four bytes and that buffer-size validation prevents overread.

## Test/Build Signals
Gtest cases cover too-small, larger-than-needed, and exactly-sized local buffers.
