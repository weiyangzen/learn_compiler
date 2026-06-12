# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/MessageObjects.h

## Purpose
Declares the typed response objects and parser interfaces for lldb-server remote protocol tests.

## Important APIs/Data Structures
Parser<T>, ProcessInfo, ThreadInfo, JThreadsInfo, RegisterInfoParser, StopReply, StopReplyStop, StopReplyExit, RegisterMap, ThreadInfoMap, SplitUniquePairList, SplitPairList, make_parsing_error.

## Control Flow
The header defines lightweight data holders with static create methods returning llvm::Expected values. StopReply uses a virtual getKind plus LLVM casting helpers so tests can distinguish stop and exit replies.

## Dependencies
Depends on LLDB Host, RegisterValue, StructuredData, lldb-types, LLVM DenseMap, SmallString, Endian, Error, FormatVariadic, and standard string.

## Integration Points
Shared by TestClient.cpp, MessageObjects.cpp, and LLGSTest.cpp to express packet responses as C++ objects.

## Risks
Parser interfaces expose only selected fields, so tests may ignore packet data not modeled here. Register maps key by numeric register id and depend on matching RegisterInfo arrays.

## Test/Build Signals
Compile-time signal is successful sharing of parser declarations; runtime signal comes through TestClient templated SendMessage parsing.
