# Research: sources/llvm-project/lldb/unittests/Utility/StringExtractorGDBRemoteTest.cpp

## Purpose
Tests GDB remote-specific StringExtractor parsing for pid/tid fields, including invalid encodings, default pid handling, all-process/all-thread markers, and sequential packet fields.

## Important APIs/Data Structures
StringExtractorGDBRemote::GetPidTid, GetChar, std::optional pid/tid pairs, gmock Pair matchers, LLDB_INVALID_PROCESS_ID, LLDB_INVALID_THREAD_ID.

## Control Flow
Each case resets an extractor with a packet fragment, invokes GetPidTid with a default pid, and checks either nullopt or the parsed pair. The final test parses multiple semicolon-separated values and consumes delimiters explicitly.

## Dependencies
Depends on lldb/Utility/StringExtractorGDBRemote.h, gtest, and gmock matchers. It models remote protocol syntax without launching a server.

## Integration Points
Feeds the same pid/tid grammar used by LLDB gdb-remote packet handlers and lldb-server/debugserver client code.

## Risks
The tests pin many malformed forms, so parser relaxations may break expectations. Because only parser fragments are tested, transport escaping and full-packet checksums are outside this file.

## Test/Build Signals
Utility gtest coverage with exhaustive invalid/valid pid-tid samples and explicit cursor advancement across multiple values.
