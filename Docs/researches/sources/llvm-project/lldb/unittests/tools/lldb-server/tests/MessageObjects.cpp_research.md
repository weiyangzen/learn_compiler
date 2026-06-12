# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/MessageObjects.cpp

## Purpose
Implements parsers for lldb-server GDB remote packet response objects used by unit tests.

## Important APIs/Data Structures
ProcessInfo::create, JThreadsInfo::create, RegisterInfoParser::create, parseRegisterValue, StopReply::create, StopReplyStop/StopReplyExit, SplitUniquePairList, SplitPairList, make_parsing_error, RegisterValue ostream operator.

## Control Flow
The parsers split semicolon key/value packet text or JSON, convert fields into typed ProcessInfo/RegisterInfo/RegisterValue/StopReply objects, and return llvm::Expected errors on malformed data. Stop replies parse thread ids, thread PCs, embedded registers, and exit statuses.

## Dependencies
Depends on MessageObjects.h, lldb/Utility/Args.h, StringExtractor, StructuredData, RegisterValue, LLVM StringExtras/FormatVariadic/Error, and gtest for diagnostics.

## Integration Points
Provides the typed decoding layer between TestClient packet strings and high-level LLGSTest assertions.

## Risks
Parsing assumes required keys exist in several StringMap lookups and indexes RegInfos by packet-provided register numbers. Malformed or sparse server responses can produce parse errors or assertions.

## Test/Build Signals
No direct tests in this file, but LLDBServerTests exercise it through TestClient remote packet queries and stop replies.
